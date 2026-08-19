# simple_fetch.py

`simple_fetch.py` is a standalone script for fetching PDB structure files from the **AlphaFold Database (AFDB)** and/or **ESM Atlas**, given a set of query protein sequences. It either runs DIAMOND BLASTP itself, or accepts pre-computed hits files.

It is designed for users who want structure files for a set of query sequences without running the full AlphaTracer pipeline.

```bash
simple_fetch.py -q input.fa -d ./AT_Data/
```

---

## Requirements

**Python packages** (non-stdlib):

| Package | Purpose |
|---------|---------|
| `aiohttp` | Async HTTP downloads (AFDB + ESM Atlas) |
| `numpy` | ESM offset arrays and blob decoding |
| `requests` | Sync HTTP range requests (ESM tier 2/3) |
| `brotli` | Decompress ESM structure blobs |
| `msgpack` | Decode ESM blob format |
| `zstd` | Decompress ESM Lance column data |
| `polars` | ESM hash lookup (only if fragment coords missing from sseqid) |
| `lance` | *(First run only)* Generate `frag_paths.json` — can be uninstalled after |

Install:
```bash
pip install aiohttp numpy requests brotli msgpack-python zstd polars
pip install lance  # first run only
```

**AlphaTracer** — one of:
```bash
# Option 1: install the package
pip install -e /path/to/AlphaTracer

# Option 2: copy the three scripts to your working directory
cp alphatracer/scripts/simple_fetch.py .
cp alphatracer/utils/afdb_fetch.py .
cp alphatracer/utils/esm_atlas_fetch.py .
```

**DIAMOND** must be on `PATH` (search mode only):
```bash
conda install -c bioconda diamond
# or: brew install diamond
```

---

## The AT_Data/ directory

`-d` is required in all modes. It points to a directory with this structure:

```
AT_Data/
├── afdb_v6_reps.dmnd              AFDB DIAMOND database
├── esm_atlas.dmnd                 ESM Atlas DIAMOND database
└── esm_atlas_fragment_cache/      ESM offset cache (auto-populated)
    ├── frag_paths.json            Fragment → S3 file map (auto-generated on first run)
    └── *.npz                      Per-fragment byte-offset caches (built on demand)
```

**DIAMOND databases** must be built once from the sequence FASTA/parquet files:
```bash
diamond makedb --in afdb_v6_reps.fasta -d AT_Data/afdb_v6_reps
diamond makedb --in esm_atlas_seqs.fasta -d AT_Data/esm_atlas
```

**ESM offset cache** is populated automatically:
- `frag_paths.json` — generated on first ESM fetch (~10s, requires `lance`)
- `.npz` files — built on demand per fragment during first fetch of each fragment

You only need one `.dmnd` file if you are searching a single database.

---

## Modes

### Mode 1 — Search then fetch (default)

Runs DIAMOND against all `.dmnd` files found in `AT_Data/`, then fetches the top hits.

```bash
simple_fetch.py -q query.fasta -d AT_Data/ -o hits \
    --id 50 --qcov 80 --targets 1 --outdir pdb_hits/
```

DIAMOND command constructed internally per database:
```
diamond blastp -q query.fasta -d <db> -o hits_<n>.tsv \
    --outfmt 6 qseqid sseqid pident qcovhsp bitscore \
    --max-target-seqs <targets×5> --id <id> --query-cover <qcov> \
    --threads <threads>
```

Up to two `.dmnd` files are searched (one AFDB, one ESM Atlas). Database type (AFDB vs ESM) is auto-detected from the sseqid format of the first hit.

### Mode 2 — Fetch from existing hits files

Uses pre-computed DIAMOND hits files.

```bash
simple_fetch.py -d AT_Data/ \
    --afdb_hits hits_afdb.tsv \
    --esm_hits hits_esm.tsv \
    --fmt qseqid sseqid pident qcovhsp bitscore \
    --pident 30 --qcov 50 --targets 1 --outdir pdb_hits/
```

The `--fmt` flag must match the column layout of your hits files. ESM hits files must have sseqids in `protein_hash|fragment_id|frag_row` format (see below).

---

## ESM Atlas sseqid format

ESM Atlas DIAMOND databases use a compound sseqid:

```
protein_hash|fragment_id|frag_row
```

For example: `a3f2b91c...|142|8371`

This encodes all the information needed to locate and fetch the structure blob directly — no parquet index lookup is required.

---

## Hit selection

Hits from all databases are pooled and ranked by **bitscore** (which accounts for alignment length, unlike pident alone). The top `--targets` hits per query are selected. When a query has both AFDB and ESM Atlas hits, they compete directly on bitscore.

---

## Output files

| Source | Filename pattern |
|--------|-----------------|
| AFDB | `AF-{UniProt_ID}-F1-model_v{n}.pdb` |
| ESM Atlas | `esm_{protein_hash}.pdb` |

All files are written to `--outdir` (default: `pdb_hits/`).

---

## First-run behaviour

On first use with an ESM Atlas database:

1. `frag_paths.json` is generated automatically (~10s, requires `lance`). This maps Lance fragment IDs to S3 file paths and is saved to `AT_Data/esm_atlas_fragment_cache/frag_paths.json` for all future runs.
2. For each unique fragment accessed, a `.npz` byte-offset cache is downloaded and saved. This is a one-time ~1–2s cost per fragment (there are thousands of fragments across the full ESM Atlas).

After the first run, both caches are reused — no `lance` dependency required.

---

## All options

| Flag | Default | Description |
|------|---------|-------------|
| `-d DATA_DIR` | *(required)* | Data directory containing `.dmnd` files and `esm_atlas_fragment_cache/` |
| `-q FASTA` | — | Query FASTA — activates search mode |
| `-o BASE` | — | Output base name for DIAMOND hits (e.g. `hits` → `hits_1.tsv`, `hits_2.tsv`) |
| `--id` | 50.0 | DIAMOND minimum identity % |
| `--qcov` | 80.0 | DIAMOND minimum query coverage % |
| `--threads` | all CPUs | CPU threads for DIAMOND (search mode only) |
| `--afdb_hits FILE` | — | Pre-computed hits file against AFDB (fetch-only mode) |
| `--esm_hits FILE` | — | Pre-computed hits file against ESM Atlas (fetch-only mode) |
| `--fmt FIELD ...` | 12-column fmt 6 | Column names for hits files (`qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore`) |
| `--pident` | 0.0 | Post-filter: minimum percent identity (fetch-only mode) |
| `--targets` | 1 | Best hits to keep per query, ranked by bitscore |
| `--outdir` | `pdb_hits` | Output directory for PDB files |
