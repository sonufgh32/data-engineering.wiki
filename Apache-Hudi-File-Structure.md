# Overview
Apache Hudi organizes data in a versioned, transactional file layout on top of a data lake (HDFS, Amazon S3, Azure ADLS, Google Cloud Storage).
A Hudi table is more than just Parquet files—it includes:
- Base data files
- Log (delta) files
- Metadata
- Timeline and commit information

This file structure allows Hudi to support upserts, deletes, incremental queries, and time travel.

## High‑Level Directory Layout
A typical Apache Hudi table looks like this:
```
<base_path>/
├── .hoodie/
│   ├── hoodie.properties
│   ├── timeline/
│   ├── metadata/
│   └── auxiliary/
├── partition_1/
│   ├── filegroup_1.parquet
│   ├── filegroup_1.log.1
│   ├── filegroup_1.log.2
│   └── ...
├── partition_2/
│   └── ...
└── ...
```

## .hoodie Directory (Control Plane)
The .hoodie directory is the heart of Apache Hudi.

It stores all metadata required for ACID guarantees.

**Key Components Inside .hoodie**
```
.hoodie/
├── hoodie.properties
├── timeline/
├── metadata/
└── auxiliary/
```

### hoodie.properties
Contains table‑level configuration such as:
- Table name
- Table type (COW or MOR)
- Record key fields
- Partition path fields
- Precombine field

Example (simplified):
```
hoodie.table.name=orders_hudi
hoodie.datasource.write.table.type=COPY_ON_WRITE
hoodie.datasource.write.recordkey.field=order_id
hoodie.datasource.write.partitionpath.field=order_date
```

### timeline/ (Commit History)
The timeline tracks every write action on the table.
```
timeline/
├── 20240110123000.commit
├── 20240111103000.commit
├── 20240112104500.deltacommit
├── 20240113120000.compaction.requested
└── 20240113120000.compaction.completed
```

**Timeline File Types**
File | Purpose
-- | --
.commit | Completed batch write
.deltacommit | Completed streaming write
.inflight | Write in progress
.requested | Pending operation
.rollback | Rolled‑back write
.compaction | MOR compaction tracking

✅ Enables time **travel**, **rollback**, and **incremental reads**

### metadata/ (Hudi Metadata Table)
Stores optimized metadata such as:
- File listings
- Column stats
- Partition information

Purpose:
- Avoids expensive cloud‑storage listings
- Improves query performance

```
.hoodie/metadata/
├── files/
├── column_stats/
└── partitions/
```

#### Partition Directories (Data Plane)
Hudi data is stored under partition paths, based on table configuration.

Example:
```
order_date=2024-01-10/
order_date=2024-01-11/
```

Each partition contains File Groups.

#### File Groups (Core Storage Unit)
A File Group represents all versions of data for a given key‑range.

A file group consists of:
- One base file
- Zero or more log files

```
<file_group_id>.parquet        (Base File)
<file_group_id>.log.1          (Log File)
<file_group_id>.log.2
```

#### Base Files
Base files are columnar data files:
- Format: Parquet (default) or ORC
- Immutable once written
- Contain compacted data

Example:
```7b9f1a03-9c6f-4e.parquet```

Used heavily in:
- Copy‑on‑Write tables
- Read‑optimized queries

## Log Files (Delta Files – MOR Tables)
Log files capture incremental updates and deletes.
- Format: Avro (internally)
- Append‑only
- Used only in Merge‑on‑Read (MOR) tables

Example:
```
7b9f1a03-9c6f-4e.log.1
7b9f1a03-9c6f-4e.log.2
```

**At Read Time**
- Base file + log files are merged
- Or merged later via compaction

## Copy‑on‑Write (COW) File Structure
```
partition/
└── filegroup_1.parquet
└── filegroup_2.parquet
```
- No log files
- Updates rewrite entire Parquet files
- Reads are fast and simple

✅ Best for batch analytics

## Merge‑on‑Read (MOR) File Structure
```
partition/
├── filegroup_1.parquet
├── filegroup_1.log.1
├── filegroup_1.log.2
└── ...
```

- Faster ingestion
- Requires compaction
- Supports near‑real‑time data

✅ Best for streaming and CDC

## Compaction Files (MOR Only)
Compaction merges base + log files to create new base files.

Timeline entries:
```
.compaction.requested
.compaction.inflight
.compaction.completed
```
Result:
```
Old parquet + logs → New parquet
```

## Time Travel & Incremental Reads
Hudi maintains older file versions until cleaning occurs.

You can:
- Query data as of a commit
- Read only the changed records since last commit

Enabled by:
- Timeline
- Versioned file structure

## Cleanup & Archival
Over time:
- Old file versions get cleaned
- Timeline files get archived

Directories involved:
```
.hoodie/timeline/
.hoodie/archive/
```

This keeps metadata manageable while preserving recent versions.

## Summary Diagram
```
Hudi Table
│
├── .hoodie/            ← Metadata & Timeline
│
├── partition/
│   ├── base.parquet     ← Base File
│   ├── log.1            ← Delta Log (MOR)
│   └── log.2
│
└── partition/
```

## Key Takeaways
- .hoodie = transaction & control layer
- Partitions = data layout
- File Groups = unit of updates
- Base + Log files = upserts & incremental processing
- Timeline = ACID, rollback, time travel

Apache Hudi’s file structure is what turns a data lake into a transactional system.
