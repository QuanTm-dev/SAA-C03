# Amazon Athena

## Overview

- Querying service that uses standard SQL to query data in S3 and other data sources
- Serverless
- Natively supports S3 as a data source

## Pricing

- You pay only for the data scanned by your queries

## Schema-on-read

- You define a schema, and every query passes the raw data through it
- The schema acts like a transformation pipeline, converting raw data into a table-like view
- The original data is never altered
- The resulting virtual tables are queried using standard SQL

## Query output

- Query results are written to S3
- Other AWS services consume the results from S3

## Athena Federated Query

- Lets Athena query data from sources other than S3
- How it works: Athena Federated Query uses data source connectors that run on AWS Lambda to translate the data from the source into a table-like format that Athena can query.

## When to use Athena

- Querying data without modifying the original data
- Ad-hoc or occasional queries
- Querying AWS service logs
- Querying data with the AWS Glue Data Catalog
