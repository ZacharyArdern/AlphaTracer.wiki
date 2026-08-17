# Sketch Code

AlphaTracer uses a fast min-hash sketching approach to search protein sequence databases. The implementation is written in Rust for performance and exposed to Python via a compiled extension.

## Naming

| Context | Name | Notes |
|---|---|---|
| Rust crate (internal) | `recoded_sketch` | Library crate; also builds CLI binaries |
| pip package | `alphatracer-sketch` | Installed via `pip install alphatracer-sketch` |
| Python import | `alphatracer_sketch` | `import alphatracer_sketch` |
| Source folder | `alphatracer/recoded_sketch/` | Lives inside the AlphaTracer repo |

The Rust crate is named `recoded_sketch` because the core idea is sketching over **recoded** (reduced) amino acid alphabets. The pip package is named `alphatracer-sketch` to make clear it is AlphaTracer-specific (it includes PAE parsing alongside the sketch search).

## How it works

### Reduced alphabets

Rather than working with all 20 amino acids, sequences are first recoded into a smaller alphabet. This makes distant homologues more likely to share k-mers, improving sensitivity. Four schemes are supported:

#### `murphy2000_4` — 4 groups

| Group | Amino acids |
|---|---|
| 0 | L V I M C |
| 1 | A G S T P |
| 2 | F Y W |
| 3 | E D N Q K R H |

#### `murphy2000_5` — 5 groups (default)

| Group | Amino acids |
|---|---|
| 0 | L V I M C |
| 1 | A G S T P |
| 2 | F Y W |
| 3 | E D N Q |
| 4 | K R H |

#### `murphy2000_8` — 8 groups

| Group | Amino acids |
|---|---|
| 0 | L V I M C |
| 1 | G A |
| 2 | T S |
| 3 | P |
| 4 | F Y W |
| 5 | E D N Q |
| 6 | K R |
| 7 | H |

#### `dayhoff1978_6` — 6 groups

| Group | Amino acids |
|---|---|
| 0 | I L M V |
| 1 | A G P S T |
| 2 | F W Y |
| 3 | D E N Q |
| 4 | H K R |
| 5 | C |

*Reference: Murphy et al. (2000) Protein Eng. 13(3):149–152; Dayhoff et al. (1978) Atlas of Protein Sequence and Structure.*

### Min-hash sketching

For each sequence, all k-mers are enumerated over the recoded alphabet and hashed using a polynomial rolling hash. The `n_hash` smallest hash values are kept as the sketch. Two sequences that share many small hashes are likely similar.

Containment is reported as `shared / n_hash_search` — the fraction of the query's sketch that matches the target.

### Index format (SKETCHIDX4)

The `.sidx` index file stores an inverted index: for each k-mer hash, the list of sequence IDs that contain it (delta-coded with VarInt encoding). The header records the recoding scheme and k so a query never needs to specify them manually.

## Python API

```python
import alphatracer_sketch
import numpy as np

# Search a FASTA file against an index
results = alphatracer_sketch.search_fasta(
    "afdb.sidx",
    "query.fasta",
    top_k=5,
    min_shared=2,
    n_hash_search=0,   # 0 = use full sketch
)
# Returns list of (query_id, row_idx, shared_kmers, containment)

# Parse AlphaFold PAE JSON files
matrices = alphatracer_sketch.parse_pae_batch(paths, step=4)
# Returns list of (path, n_full, n_out, raw_bytes)
# Convert to numpy:
for path, n_full, n_out, raw in matrices:
    mat = np.frombuffer(raw, dtype=np.float32).reshape(n_out, n_out)
```

Both functions release the Python GIL and run fully parallel via Rayon.

## CLI binaries

The same Rust crate also builds standalone binaries (built with `cargo build --release`):

| Binary | Purpose |
|---|---|
| `index-seqs` | Build a `.sidx` index from sequence parquet files |
| `search` | Search a FASTA against a `.sidx` index |
| `sketch` | Build sketch parquet files |
| `parse-pae` | Parse PAE JSON files (batch, outputs raw binary to stdout) |

## Building

```bash
# CLI binaries
cd alphatracer/recoded_sketch
cargo build --release

# Python extension (requires maturin)
pip install maturin
maturin develop --release
```
