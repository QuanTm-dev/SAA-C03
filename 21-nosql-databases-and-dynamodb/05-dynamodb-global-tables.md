# DynamoDB Global Tables

## Overview

- Provides multi-master global replication of DynamoDB tables
- Tables are created in multiple AWS Regions and added to the same global table
- All tables in a global table can be both read and written to

## Replication

- By default, replication is asynchronous
- Generally completes in less than a second

## Conflict resolution

- By default, last writer wins resolves conflicts when the same item is written in different Regions

## Read consistency

- Strongly consistent reads work in the Region where the write occurred
- By default, reads in all other Regions are always eventually consistent

## Benefits

- Provides global high availability
- Improves global performance of applications
