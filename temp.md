# Redshift Architecture

## Overview

- Column-based data warehousing product within AWS — data is stored in columns instead of rows
- Petabyte-scale
- Uses SQL-like syntax for querying
- Supports standard JDBC and ODBC drivers (standard SQL database drivers) for connecting

## OLAP vs OLTP

- Redshift is an OLAP (Online Analytical Processing) database
- OLAP is used for analytical queries and reporting
- OLTP (Online Transaction Processing) is used for transactional operations, e.g. processing orders and payments

## Deployment Model

- Not serverless — you are provided a cluster of nodes (a server)
- Provisioning the cluster takes time, unlike Athena
- Runs in one AZ by default

## Cluster Architecture

- Two node types: leader node and compute node

### Leader Node

- Plans and coordinates queries
- Aggregates results from the compute nodes

### Compute Node

- Executes queries assigned by the leader node
- Returns results to the leader node
- Partitioned into slices
- Each slice has its own memory and disk space

## Querying Data

- Data generally needs to be loaded into Redshift before it can be queried
- Redshift Spectrum queries data in S3 without loading it into Redshift
- Federated Query queries data in other databases (e.g. RDS, Aurora) without loading it into Redshift

## Loading Data

- Firehose or DMS can be used to load data into Redshift

## Networking

- Enhanced VPC Routing routes traffic between the cluster and other AWS services through your VPC
- Without it, traffic uses the default public internet path

## High Availability and Backups

- Data in each compute node is replicated to another compute node in the cluster for high availability
- Backups can be taken automatically or manually
- Backups are stored in S3
- Automated backups have a retention period
- Manual backups can be retained indefinitely
- Snapshots are incremental. Only data changed since the last snapshot is saved
