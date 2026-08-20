# simple_fetch.py

`simple_fetch.py` is a standalone script for fetching PDB structure files from the **[AlphaFold Database (AFDB)](https://alphafold.ebi.ac.uk/)** and/or **[ESM Atlas](https://biohub.ai/esm/protein/atlas)** (Biohub, 2026 — not to be confused with the earlier ESM Atlas from Meta AI), given a set of query protein sequences. It either runs DIAMOND BLASTP itself, or accepts pre-computed hits files.

It is designed for users who want structure files for a set of query sequences without running the full AlphaTracer pipeline. The script forms the retrieval core of the larger [AlphaTracer](https://github.com/ZacharyArdern/AlphaTracer) pipeline, which extends it with homology-based structural modelling, de novo inference of structures for sequences without database hits, and structure-based homology search.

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
| `polars` | ESM hash lookup via local parquet index |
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
├── afdb_v6_reps.dmnd                    AFDB DIAMOND database          [required]
├── esm_atlas.dmnd                       ESM Atlas DIAMOND database     [required if searching ESM]
├── folds_1B_index/
│   └── merged/
│       └── prefix_*.parquet             ESM hash lookup index          [optional, recommended]
│                                        16 files, ~19 GB total
└── esm_atlas_fragment_cache/            ESM offset cache
    ├── frag_paths.json                  Auto-generated on first run
    └── *.npz                            Built on demand per fragment
```

### Required files (must be provided)

**DIAMOND databases** — built once from sequence FASTA files:
```bash
diamond makedb --in afdb_v6_reps.fasta -d AT_Data/afdb_v6_reps
diamond makedb --in esm_atlas_seqs.fasta -d AT_Data/esm_atlas
```

Only the databases you intend to search need to be present (see [AFDB-only or ESM-only search](#afdb-only-or-esm-only-search)).

**ESM hash lookup index** (`folds_1B_index/merged/prefix_*.parquet`) — 16 parquet files (~19 GB total) mapping `protein_hash` → `(fragment_id, frag_row)`. When present, structures are fetched directly via S3 byte-range requests (~0.7 s each). When absent, all ESM hits fall back to the Biohub API, which is substantially slower. Built once from the ESM Atlas Lance dataset on S3 using `build_fragment_index.py` (see [build_fragment_index](build_fragment_index)); transfer to remote systems as needed.

### Auto-built on first run

| File | How | Requires |
|------|-----|---------|
| `esm_atlas_fragment_cache/frag_paths.json` | Scans ESM Lance dataset on S3 (~10s) | `pip install lance` |
| `esm_atlas_fragment_cache/{id}.npz` | Downloaded per fragment on first access | internet |

After the first run both caches are reused with no further dependencies.

`AT_ESM_DIR` is set automatically to the `-d` directory — no environment variable configuration needed.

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

Up to two `.dmnd` files are searched (one AFDB, one ESM Atlas). Database type is auto-detected from the sseqid format of the first hit. If hits files already exist from a previous run, DIAMOND is skipped — use `--force` to rerun.

### Mode 2 — Fetch from existing hits files

Uses pre-computed DIAMOND hits files.

```bash
simple_fetch.py -d AT_Data/ \
    --afdb_hits hits_1.tsv \
    --esm_hits hits_2.tsv \
    --fmt qseqid sseqid pident qcovhsp bitscore \
    --pident 30 --qcov 50 --targets 1 --outdir pdb_hits/
```

---

## AFDB-only or ESM-only search

**Search mode** — the script auto-discovers all `.dmnd` files in `AT_Data/`. To restrict the search, simply place only the relevant database(s) in that directory:

```bash
# AFDB only — only afdb_v6_reps.dmnd present in AT_Data/
simple_fetch.py -q query.fasta -d AT_Data/ -o hits --outdir pdb_hits/

# ESM Atlas only — only esm_atlas.dmnd present in AT_Data/
simple_fetch.py -q query.fasta -d AT_Data/ -o hits --outdir pdb_hits/
```

**Fetch-only mode** — specify only the hits file you want to use:

```bash
# AFDB only
simple_fetch.py -d AT_Data/ --afdb_hits hits_afdb.tsv --outdir pdb_hits/

# ESM Atlas only
simple_fetch.py -d AT_Data/ --esm_hits hits_esm.tsv --outdir pdb_hits/
```

---

## AFDB accession formats

Standard UniProt-based entries (`AF-A0A1Z4MZ40-F1`) are fetched from `alphafold.ebi.ac.uk` using model v6. Non-UniProt entries with zero-padded numeric IDs (`AF-0000000004497602`) use model v1 and are handled automatically.

---

## ESM Atlas header format and structure retrieval

ESM Atlas DIAMOND databases use sseqids of the form:

```
<protein_hash>|<source_id>|<source>
```

where `protein_hash` is a 32-character hex string uniquely identifying the sequence (e.g. `0000052aa00ab212061f7c6987fd87ae`), `source_id` is the accession in the originating database (e.g. `UPI002691CCB2`, `MGYP000957791823`), and `source` is one of `uniparc`, `mgy`, `spire`, `img_m`, `img_vr`. Only the protein_hash is used for structure retrieval.

### Structure retrieval

ESM Atlas PDB structures are retrieved from the [folds_1B Lance dataset](https://esm-protein-atlas.s3.us-west-2.amazonaws.com/v1/folds/folds_1B.lance/) hosted on S3. Structures are stored as compressed blobs within large fragment files; fetching a single structure requires knowing which fragment file it lives in and its byte offset within that file.

The primary retrieval path (faster) resolves `protein_hash → (fragment_id, frag_row)` via the local **`folds_1B_index/merged/prefix_*.parquet`** index, then fetches only the relevant byte range from S3 directly — typically ~0.7 s per structure regardless of the fragment size. This avoids downloading multi-gigabyte fragment files.

The 16 parquet files (~19 GB total) are partitioned by the first hex character of the protein_hash (`prefix_0.parquet` through `prefix_f.parquet`), collectively covering all ~1.1 billion sequences in the folds_1B dataset. They are not downloaded automatically; see [`build_fragment_index.py`](build_fragment_index) for how to generate them.

If a hash is not found in the index (e.g. sequences from a DIAMOND database built from a source not in folds_1B), the script falls back to the **Biohub API** (`biohub.ai`), which accepts protein_hashes directly but involves an async job queue and is substantially slower.

---

## Hit selection

Hits from all databases are pooled and ranked by **bitscore** (which accounts for alignment length, unlike pident alone). The top `--targets` hits per query are selected. When a query has both AFDB and ESM Atlas hits, they compete directly on bitscore.

---

## Output files

| Source | Filename pattern |
|--------|-----------------|
| AFDB (UniProt) | `AF-{ID}-F1-model_v6.pdb` |
| AFDB (numeric) | `AF-{ID}-model_v1.pdb` |
| ESM Atlas | `esm_{protein_hash}.pdb` |

All files are written to `--outdir` (default: `pdb_hits/`).

---

## All options

| Flag | Default | Description |
|------|---------|-------------|
| `-d DATA_DIR` | *(required)* | Data directory containing `.dmnd` files, `folds_1B_index/`, and `esm_atlas_fragment_cache/` |
| `-q FASTA` | — | Query FASTA — activates search mode |
| `-o BASE` | — | Output base name for DIAMOND hits (e.g. `hits` → `hits_1.tsv`, `hits_2.tsv`) |
| `--id` | 50.0 | DIAMOND minimum identity % |
| `--qcov` | 80.0 | DIAMOND minimum query coverage % |
| `--threads` | all CPUs | CPU threads for DIAMOND |
| `--force` | off | Re-run DIAMOND even if hits files already exist |
| `--afdb_hits FILE` | — | Pre-computed hits file against AFDB (fetch-only mode) |
| `--esm_hits FILE` | — | Pre-computed hits file against ESM Atlas (fetch-only mode) |
| `--fmt FIELD ...` | 12-column fmt 6 | Column names for hits files |
| `--pident` | 0.0 | Post-filter: minimum percent identity (fetch-only mode) |
| `--targets` | 1 | Best hits to keep per query, ranked by bitscore |
| `--outdir` | `pdb_hits` | Output directory for PDB files |
