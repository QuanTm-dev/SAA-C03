# DynamoDB - Architecture

## Overview

- NoSQL, fully managed Database-as-a-Service (DBaaS) product
- Public service
- Wide column key/value database
- Provides the database itself as a service
- RDS provides a database server instead
- Fast

## Resilience and durability

- Regionally resilient
- Can optionally be made globally resilient
- Data is replicated across multiple storage nodes by default
- Data is encrypted at rest by default

## Event-driven integration

- Allows event-driven integration
- Actions can be triggered when data changes

## Capacity

- Two capacity modes:
  - On-demand performance capacity: scales automatically based on the workload
  - Provisioned performance capacity: you set the RCUs and WCUs for the table
- Capacity is measured in read and write throughput:
  - 1 RCU = 4 KB per second
  - 1 WCU = 1 KB per second

## Tables and primary keys

- A table is a collection of items sharing the same primary key attribute (e.g., `userId`)
- Primary key type is chosen when configuring the table:
  - Simple (Partition)
  - Composite (Partition and Sort)
- Every item in the table needs a unique primary key
- Each item can be at most 400 KB

## Backups

### On-demand backups

- Full table snapshot
- Retained until you delete it
- Supports same-region or cross-region restore
- Indexes or encryption can be modified during restore

### Point-in-time recovery (PITR)

- Disabled by default
- When enabled, keeps a continuous change history
- Recovery window is 35 days by default and is configurable
- Restore to any point in the window with 1-second granularity

## Exam consideration (No Anki cards needed)

- If you see NoSQL, jump towards DynamoDB
- If you see relational data, it is not DynamoDB
- If you see key value and DynamoDB is an answer, it is likely the proper choice
- Access to DynamoDB is from the console, CLI, or API. There is no SQL available
