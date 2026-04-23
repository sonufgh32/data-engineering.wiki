# Overview

A Delta Table is a storage format built on top of data lakes that brings ACID transactions, schema enforcement, time travel, and high-performance analytics to big data workloads. It is the foundation of Delta Lake, commonly used with Apache Spark, Databricks, and modern lakehouse architectures.

Delta Tables store data as Parquet files while maintaining a transaction log (```_delta_log```) that tracks all changes made to the table.

## Why Delta Tables?

Traditional data lakes using raw Parquet or CSV files face challenges such as:
- No transaction consistency
- Data corruption during concurrent writes
- Difficult schema updates
- No version history
- Slow metadata operations

Delta Tables solve these issues.

Benefits
- ✅ **ACID Transactions** – Ensures data operations are reliable, consistent, and safe even during failures.
- ✅ **Schema Enforcement** – Prevents invalid or mismatched data from being written to the table.
- ✅ **Schema Evolution** – Allows table structure changes like adding new columns without breaking pipelines.
- ✅ **Time Travel** – Lets you query or restore previous versions of data.
- ✅ **Scalable Metadata Handling** – Efficiently manages metadata for millions of files and large datasets.
- ✅ **Supports Batch + Streaming** – Works for both scheduled bulk loads and real-time data ingestion.
- ✅ **Fast Reads with File Pruning** – Reads only required files, improving query speed.
- ✅ **Upserts / Deletes / Merges** – Supports update, insert, delete, and merge operations easily.
- ✅ **Open Source Format** – Freely available standard supported by multiple tools and vendors.

## Architecture of Delta Table
```
Delta Table
│
├── Data Files (Parquet)
│   ├── part-0001.parquet
│   ├── part-0002.parquet
│
└── _delta_log/
    ├── 00000000000000000000.json
    ├── 00000000000000000001.json
    ├── 00000000000000000002.json
    └── checkpoint.parquet
```

## Components
**1. Data Files** - Actual records are stored in Parquet files.

**2. Transaction Log (_delta_log)**
Tracks:
- Inserts
- Updates
- Deletes
- Schema changes
- Table versions
- Metadata

**3. Checkpoints** - Periodic Parquet snapshots of logs to improve read performance.

## How Delta Works

Whenever data changes:
- New Parquet files are created
- Old files are marked removed
- A new JSON log entry is added
- Readers always see a consistent snapshot


## Purpose of Checkpoints in Delta Tables

A checkpoint in a Delta Table is a compact Parquet snapshot of the table state at a specific version. It is created to avoid replaying every JSON transaction log file from the beginning.

## Why checkpoints are needed

Without checkpoints:
- If _delta_log has thousands of JSON files, the engine would need to read all of them one by one.
- Table loading becomes slower over time.

With checkpoints:
- Engine starts from the latest checkpoint.
- Then reads only JSON files created after that checkpoint.
- Much faster metadata loading.

Example
```
_delta_log/
00000000000000000000.json
00000000000000000001.json
00000000000000000002.json
00000000000000000003.json
00000000000000000004.json
00000000000000000005.checkpoint.parquet
00000000000000000006.json
00000000000000000007.json
```

When reading latest table version:
- 1. Load checkpoint at version 5
- 2. Apply JSON logs 6 and 7
- 3. Final snapshot = latest state

## How system knows which JSON file to take

Delta Lake uses version numbers in filenames.

Each file is sequential:
```
00000000000000000000.json
00000000000000000001.json
00000000000000000002.json
```

So the engine:
- Finds latest checkpoint version
- Reads next JSON files in numeric order
- Stops at latest committed version

This guarantees consistency.

## If multiple JSON files exist

Each JSON file represents one transaction commit.

Example:
- ```00000000000000000008.json``` = insert operation
- ```00000000000000000009.json``` = delete operation
- ```00000000000000000010.json``` = merge operation

To build current table:

Checkpoint + all later JSON commits in order.

## Simple Analogy

Think of checkpoint as a game save point.

Instead of replaying whole game from level 1:
- Load save point
- Continue from there

## Default checkpoint frequency

Usually every 10 commits (configurable in Delta Lake).

A Delta Lake table normally creates checkpoints periodically (for example, every 10 commits by default), so over time ```_delta_log``` can contain many checkpoint versions.

## Summary
- JSON files = transaction history
- Checkpoint = summarized latest state till version N
- Reader uses latest checkpoint + newer JSON logs
- Faster startup and scalable metadata handling