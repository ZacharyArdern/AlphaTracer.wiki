# build_fragment_index.py

Builds the local ESM Atlas hash lookup index (`folds_1B_index/merged/prefix_*.parquet`) required by `simple_fetch.py` for ESM structure retrieval.

The index maps each `protein_hash` → `(fragment_id, frag_row)`, enabling fast lookup of where each ESM Atlas structure blob is stored in the Lance dataset on S3.

---

## When to run

Run once per machine where you want to use `simple_fetch.py` with an ESM Atlas DIAMOND database. The output (~19 GB, 16 parquet files) can also be transferred to other systems rather than rebuilding.

---

## Requirements

```bash
pip install lancedb pyarrow duckdb
```

Internet access to `s3://esm-protein-atlas` (public, no credentials required).

---

## Usage

```bash
# Full build: scan S3 + write merged index (~96 min)
python build_fragment_index.py

# If chunk parquets already exist, rebuild merged/ only (~10 min)
python build_fragment_index.py --index-only
```

Output is written relative to the script's location:

```
<script_dir>/
└── folds_1B_index/
    ├── chunks/
    │   └── chunk_00.parquet … chunk_15.parquet   intermediate (can delete after)
    └── merged/
        └── prefix_0.parquet … prefix_f.parquet   final index (~19 GB, 16 files)
```

Place the `folds_1B_index/` directory inside your `AT_Data/` folder (or anywhere — point `simple_fetch.py` at the parent with `-d`).

---

## How it works

**Stage 1 — `main()`** (~96 min, 16 threads)

Connects to the public ESM Atlas Lance dataset on S3, lists all ~109,554 fragments, and scans each fragment's `protein_hash` column in parallel. Writes 16 intermediate chunk parquets to `folds_1B_index/chunks/`. Resumable: already-completed fragments are skipped on restart.

**Stage 2 — `build_index_only()`** (~10 min)

Merges all chunk parquets into 16 final files partitioned by the first hex character of `protein_hash` (`prefix_0.parquet` … `prefix_f.parquet`), sorted within each file. This partitioning means `simple_fetch.py` only reads one ~1.2 GB file per lookup batch rather than scanning all 19 GB.

Total entries: ~1.1 billion (one per ESM Atlas structure).
