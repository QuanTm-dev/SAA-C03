# ElastiCache

## Overview

- Managed in-memory cache service
- Supports Redis and Memcached

## Use cases

- Caches data for read-heavy workloads with low latency requirements
- Stores session data for stateless applications

## Benefits

- Reduces database load
- Allows cost savings on the database
- Improves application performance

## Memcached vs Redis

### Memcached

- Supports only simple data structures
- No replication
- No backup
- Supports multi-threading
  - Can improve performance for read-heavy workloads

### Redis

- Supports complex data structures
- Supports Multi-AZ replication
- Supports backup and restore
- Supports transactions
