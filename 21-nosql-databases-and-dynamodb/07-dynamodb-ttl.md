# DynamoDB TTL

## Overview

- Time to Live (TTL) lets you define a per-item timestamp marking when the item is no longer needed
- Expired items are deleted automatically from the table

## Enabling TTL

- TTL is enabled per table
- You specify the attribute that stores each item's expiration timestamp
- The timestamp is in seconds since the epoch (Unix time)

## Deletion process

- A background process periodically scans the table for items with expired timestamps and marks them for deletion
- Items can still be read until they are actually deleted
- A second background process scans for items marked for deletion and removes them from the table

## Performance and cost

- TTL deletes don't impact table performance
- TTL deletes don't consume or charge RCU/WCU
- TTL delete operations are added to DynamoDB Streams
