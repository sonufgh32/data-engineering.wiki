# Overview

In modern data platforms like Apache Hive, Apache Spark, Databricks, Snowflake, and Amazon Athena, tables are commonly classified into Managed Tables and External Tables depending on who controls the data files and metadata.

Understanding this difference is important for storage management, governance, and lifecycle operations.

## Managed Table
A Managed Table (also called Internal Table) is a table where the database engine manages both:
- Metadata (schema, partitions, table definition)
- Physical Data Files

When you drop the table, both metadata and data files are usually deleted.

Characteristics
- ✅ System owns the table storage
- ✅ Default storage location used
- ✅ Easier lifecycle management
- ✅ Best for temporary or fully controlled datasets

Example
```
CREATE TABLE sales (
   id INT,
   amount DOUBLE
);
```

If no location is specified, the engine stores data in its default warehouse path.

Example:
```
/user/hive/warehouse/sales/
```

**Drop Behavior**
```
DROP TABLE sales;
```

**Result:**
- Table metadata removed
- Data files deleted

## External Table

An External Table stores only metadata in the catalog, while the actual data remains in an external location such as:
- Amazon S3
- Azure Data Lake Storage
- Google Cloud Storage
- HDFS path
- Shared file systems

Dropping the table removes metadata only, not the files.

**Characteristics**
- ✅ Data stored outside warehouse
- ✅ Safe metadata deletion
- ✅ Shared by multiple engines
- ✅ Ideal for data lakes

Example
```
CREATE EXTERNAL TABLE sales_ext (
   id INT,
   amount DOUBLE
)
LOCATION 's3://company-data/sales/';
```

**Drop Behavior**
```
DROP TABLE sales_ext;
```

**Result:**
- Metadata deleted
- Files remain in storage

## Key Differences
Feature | Managed Table | External Table
-- | -- | --
Data Ownership | Engine owns data | User owns data
Metadata Ownership | Engine | Engine
Storage Location | Default warehouse | Custom path
DROP TABLE | Deletes data + metadata | Deletes metadata only
Best Use Case | Controlled warehouse workloads | Shared data lake workloads

## Real-World Usage
**Managed Tables Used For**
- Temporary staging tables
- Internal analytics datasets
- Curated warehouse layers

**External Tables Used For**
- Raw data lakes
- Multi-engine access
- Apache Spark + Amazon Athena + Trino shared access
Long-term storage on Amazon S3

## Best Practice
**Use:**
- **Managed tables** for fully controlled warehouse data
- **External tables** for data lake architectures and shared storage

## Summary Diagram
```
Managed Table:
Database --> Metadata + Data

External Table:
Database --> Metadata
Storage  --> Data Files
```