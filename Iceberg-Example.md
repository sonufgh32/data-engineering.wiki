## Create a CloudFormation Stack
```
AWSTemplateFormatVersion: "2010-09-09"
Description: AWS CloudFormation which creates the resources for the aws iceberg glue tutorial 

Parameters:
  S3PySparkBucketName:
    Type: String
    Description: Bucket name for the aws tutorial
    Default: iceberg-tutorial-data
Resources:
  S3BucketForData:
    Type: AWS::S3::Bucket
    Properties: 
      BucketName: !Sub '${S3PySparkBucketName}-${AWS::AccountId}'
      Tags:
      - Key: BucketName
        Value: !Sub '${S3PySparkBucketName}-${AWS::AccountId}'

  GlueDatabase:
    Type: AWS::Glue::Database
    Properties: 
      CatalogId: !Ref AWS::AccountId
      DatabaseInput: 
        Name: !Sub 'iceberg-db-${AWS::AccountId}'
        Description: "This database contains the tables for the iceberg tutorial"

  AthenaSQLWorkGroup:
    DependsOn: 
    - GlueDatabase
    - S3BucketForData
    Type: AWS::Athena::WorkGroup
    Properties:
      Name: sql-engine-workgroup
      Description: Athena SQL Workgroup
      State: ENABLED
      WorkGroupConfiguration:
        ResultConfiguration:
          OutputLocation: !Sub s3://${S3PySparkBucketName}-${AWS::AccountId}/athena_results
        EnforceWorkGroupConfiguration: true
        PublishCloudWatchMetricsEnabled: true

  AthenaSparkWorkGroup:
    DependsOn: 
    - GlueDatabase
    - S3BucketForData
    - AthenaSQLWorkGroup
    Type: AWS::Athena::WorkGroup
    Properties:
      Name: spark-engine-workgroup
      Description: Athena Spark Workgroup
      State: ENABLED
      WorkGroupConfiguration:
        EngineVersion:
          SelectedEngineVersion: Athena engine version 3
        ResultConfiguration:
          OutputLocation: !Sub s3://${S3PySparkBucketName}-${AWS::AccountId}/athena_results
        PublishCloudWatchMetricsEnabled: true

Outputs:
  SQLWorkgroup:
    Value: !Ref AthenaSQLWorkGroup

  SparkWorkgroup:
    Value: !Ref AthenaSparkWorkGroup
  
  S3Bucket:
    Value: !Ref S3BucketForData
```


## Upload data files to S3
- Go to this location https://github.com/sonufgh32/data-engineering
- Copy the entire datasets/ folder into the S3 bucket created by CloudFormation in above step

## Athena
**Go to Athena**

**Select ```AthenaSQLWorkGroup``` workgroup**

**Use below code to create a table using csv files**
```
CREATE EXTERNAL TABLE f1_strategy_raw (
    Driver string,
    LapNumber string,
    Compound string,
    Stint string,
    TyreLife string,
    Position string,
    LapTime string,
    Race string,
    Year string,
    LapTime_Delta string,
    Cumulative_Degradation string,
    PitStop string,
    PitNextLap string,
    RaceProgress string,
    Normalized_TyreLife string,
    Position_Change string
)
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.OpenCSVSerde'
WITH SERDEPROPERTIES (
  'separatorChar' = ',',
  'quoteChar' = '"',
  'escapeChar' = '\\'
)
LOCATION 's3://<S3_BUCKET_NAME>/datasets/f1_strategy/'
TBLPROPERTIES (
  'skip.header.line.count'='1'
);
```

**Create iceberg table**
```
CREATE TABLE f1_strategy_iceberg (
    Driver string,
    LapNumber string,
    Compound string,
    Stint string,
    TyreLife string,
    Position string,
    LapTime string,
    Race string,
    Year string,
    LapTime_Delta string,
    Cumulative_Degradation string,
    PitStop string,
    PitNextLap string,
    RaceProgress string,
    Normalized_TyreLife string,
    Position_Change string
)
LOCATION 's3://iceberg-tutorial-data-741448939728/iceberg/f1_strategy/'
TBLPROPERTIES ('table_type'='ICEBERG');
```

**Insert records into iceberg table**
```
INSERT INTO f1_strategy_iceberg SELECT * FROM f1_strategy_raw;
```

**Delete Records**
```
DELETE FROM f1_strategy_iceberg WHERE Driver = 'RIC';
```



**Note: After Each Operation Check Metadata Folder In Iceberg Location To Analyse How Its Working**