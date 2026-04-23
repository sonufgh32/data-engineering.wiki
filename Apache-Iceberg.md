# 🧊 What is Apache Iceberg?

Apache Iceberg is an open-source high-performance table format designed for huge analytic datasets stored in data lakes. It helps manage large tables in cloud/object storage like Amazon Web Services S3, Microsoft ADLS, and Google GCS.

### Iceberg solves common data lake problems such as:
- Slow queries on massive datasets
- Schema changes becoming messy
- Partition management complexity
- Concurrent reads/writes issues
- Lack of ACID transactions

## Apache Iceberg Architecture

Apache Iceberg uses a metadata-driven architecture to manage huge tables efficiently on data lakes like Amazon Web Services S3, Microsoft ADLS, and Google GCS.

### 🏗️ Core Components
```
Query Engine (Spark / Flink / Trino)
            ↓
      Catalog Layer
            ↓
     Metadata File
            ↓
   Manifest List File
            ↓
     Manifest Files
            ↓
   Data Files (Parquet/Avro/ORC)
```
#### 🔹 1. Query Engine

Tools like Apache Spark, Apache Flink, Trino, or Presto read/write Iceberg tables.

These engines interact with Iceberg using SQL or APIs.

#### 🔹 2. Catalog Layer

The catalog stores table references and current metadata locations.

Examples:
- AWS Glue Catalog
- Hive Metastore
- Nessie
- JDBC Catalog

It tells engines where the latest table metadata file exists.

#### 🔹 3. Metadata File

This is the main control file containing:
- Current schema
- Partition spec
- Snapshot history
- Current snapshot pointer
- Manifest list location

It acts like the table brain.

#### 🔹 4. Manifest List

A manifest list contains references to multiple manifest files for one snapshot.

Used to track which manifest files belong to a table version.

#### 🔹 5. Manifest Files

Manifest files store metadata about data files:
- File path
- Partition values
- Row counts
- Column statistics
- Min/Max values

Used for fast pruning during queries.

#### 🔹 6. Data Files

Actual records are stored in:
- Parquet
- ORC
- Avro

These files sit in cloud/object storage.

## 🏗️ Why Apache Iceberg?

Traditional file-based tables (CSV, Parquet folders) have limitations. Iceberg adds a smart metadata layer.

**Benefits of Apache Iceberg**

- ✅ **ACID Transactions** – Ensures data changes are reliable, consistent, and safe even with multiple users writing simultaneously.
- ✅ **Schema Evolution** – Allows adding, renaming, or deleting columns without breaking existing data or queries.
- ✅ **Partition Evolution** – Lets you change partition strategy over time without rewriting old data.
- ✅ **Time Travel** – Enables querying previous versions of a table for auditing or recovery purposes.
- ✅ **Hidden Partitioning** – Automatically manages partitions internally so users don’t need to manually handle them.
- ✅ **Fast Metadata Queries** – Uses optimized metadata files to quickly find required data without scanning full storage.
- ✅ **Supports Batch + Streaming** – Works efficiently for both scheduled batch jobs and real-time streaming pipelines.
- ✅ **Engine Agnostic** – Can be used across multiple tools like Apache Spark, Apache Flink, Trino, and more.


## 📂 How Iceberg Works

Iceberg stores data files (usually Parquet/ORC/Avro) plus metadata files.

Components:
- **Data Files** → Actual table data
- **Manifest Files** → List of data files
- **Metadata File** → Table schema, snapshots, partitions
- **Snapshots** → Version history of table

This design avoids expensive folder listing operations.