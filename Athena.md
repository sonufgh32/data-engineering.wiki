# Overview

Amazon Web Services Athena is a serverless interactive query service that allows you to analyze data directly in Amazon S3 Amazon S3 using standard SQL. You don’t need to manage infrastructure, provision servers, or move data into databases.

Athena is built on Presto/Trino query engines and is ideal for ad-hoc analytics, reporting, log analysis, and querying large datasets stored in data lakes.

## Key Features
- ✅ **Serverless** - No servers to manage. AWS handles infrastructure, scaling, and maintenance.
- ✅ **Pay Per Query** - Charged based on data scanned per query.
- ✅ **Standard SQL Support** - Supports ANSI SQL for querying structured and semi-structured data.
- ✅ **Integration with Data Lake** - Works directly with files stored in S3.
- ✅ **Supports Multiple Formats** - CSV, JSON, Parquet, ORC, Avro, Iceberg, Hudi, Delta Lake (via connectors / integrations)
- ✅ **Fast Performance** - Columnar formats like Parquet and ORC reduce scan costs and improve speed.
- ✅ **Data Catalog Integration** - Uses **AWS Glue AWS Glue Data Catalog** for metadata management.

## Architecture
```
         +-------------------+
         |   User / BI Tool  |
         +---------+---------+
                   |
                   v
         +-------------------+
         |   AWS Athena      |
         |  SQL Query Engine |
         +---------+---------+
                   |
                   v
         +-------------------+
         | Glue Data Catalog |
         +---------+---------+
                   |
                   v
         +-------------------+
         |   Amazon S3 Data  |
         +-------------------+
```

## Example: Create External Table
```
CREATE EXTERNAL TABLE sales (
   order_id STRING,
   customer_name STRING,
   amount DOUBLE
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
LOCATION 's3://my-bucket/sales/';
```

**Example Query**
```
SELECT customer_name, SUM(amount) total_sales
FROM sales
GROUP BY customer_name
ORDER BY total_sales DESC;
```

## Partition Example
```
CREATE EXTERNAL TABLE logs (
  event_time STRING,
  user_id STRING
)
PARTITIONED BY (year STRING, month STRING)
LOCATION 's3://logs/';
```

Then:
```
MSCK REPAIR TABLE logs;
```

## Advantages
- ✅ No infrastructure management
- ✅ Fast setup
- ✅ Works with S3 data lake
- ✅ Scalable
- ✅ SQL based
- ✅ Cost effective for analytics

## Limitations
- ❌ Not ideal for high-frequency OLTP workloads
- ❌ Performance depends on file format/layout
- ❌ Charges can increase with poorly optimized queries
- ❌ Concurrent query limits apply

## Real World Data Engineering Usage

Athena is commonly used in medallion architecture:
```
Raw Zone (CSV/JSON in S3)
     ↓
Athena Exploration
     ↓
Transform with Glue / Spark
     ↓
Curated Parquet Tables
     ↓
BI Reporting
```

## Athena Workgroup
An Athena Workgroup is a logical container in Amazon Web Services AWS Athena used to separate users, teams, workloads, costs, and query settings.

It helps organizations manage multiple users running queries in Athena with different permissions, budgets, output locations, and controls.

Think of it like a workspace/environment for Athena queries.

### Why Workgroups Are Used
- ✅ **Cost Control** - Track query costs by team/project.
- ✅ **Security Isolation** - Separate access for Finance, HR, Engineering teams.
- ✅ **Query Result Location Control** - Each workgroup can store results in a separate Amazon S3 Amazon S3 bucket/path.
- ✅ **Enforce Settings** - Admins can enforce encryption, output path, engine version, and limits.
- ✅ **Performance / Governance** - Manage workloads independently.

## Key Settings in Workgroup
1. **Query Result Location**
```
s3://company-athena-results/dev/
s3://company-athena-results/prod/
```

2. **Encryption**
  - SSE-S3
  - SSE-KMS
  - Customer managed KMS keys
3. **Bytes Scanned Limits** - Set per-query or per-workgroup limits.
4. **Engine Version** - Choose Athena engine version.
5. **Metrics** - Publish query metrics to Amazon CloudWatch CloudWatch.

## Athena Workgroup Engine Types: SQL vs Spark
Workgroups can now be associated with different execution engines, mainly:
- Athena SQL Engine
- Athena for Apache Spark

So this is likely what you meant by different engine types.

### 1. SQL Workgroup (Athena SQL)

Traditional Athena workgroups use the **SQL query engine**.

**Used For**
- Running SQL queries on data in Amazon S3 Amazon S3
- Ad hoc analytics
- BI reporting
- Log analysis
- Querying Glue Catalog tables

**Example**
```
SELECT * FROM sales LIMIT 10;
```

**Best For**
- Analysts
- Data Engineers
- Dashboards
- Fast SQL exploration

### 2. Spark Workgroup (Athena for Apache Spark)

Athena also supports interactive Apache Spark notebooks.

This uses Spark workgroups instead of standard SQL workgroups.

**Used For**
- Python / PySpark notebooks
- Data transformation
- Machine learning prep
- ETL pipelines
- Advanced analytics

**Example**
```
df = spark.read.parquet("s3://bucket/sales/")
df.groupBy("country").count().show()
```

**Best For**
- Data Engineers
- Data Scientists
- Notebook users
- PySpark workloads

### Core Difference
Feature | SQL Workgroup | Spark Workgroup
-- | -- | --
Engine | Athena SQL | Apache Spark
Language | SQL | Python, PySpark, SQL
Interface | Query Editor | Notebook
Use Case | Querying data | ETL / ML / Processing
Compute Style | Query execution | Spark sessions
Best For | Analysts | Engineers / Scientists

### Architecture View
```
Athena
 ├── SQL Workgroup
 │     └── Run SQL queries
 │
 └── Spark Workgroup
       └── Run notebooks with Spark
```

### When to Use Which?
**Use SQL Workgroup When:**
- ✅ Need fast SQL on S3
- ✅ BI dashboards
- ✅ Reporting
- ✅ Ad hoc analytics

**Use Spark Workgroup When:**
- ✅ PySpark needed
- ✅ Large transformations
- ✅ Joins + ETL
- ✅ Data science workflows
- ✅ Notebook development