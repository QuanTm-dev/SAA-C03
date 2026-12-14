# DynamoDB Accelerator (DAX)

## Overview

- In-memory cache designed specifically for DynamoDB
- Provides much faster reads
- Reduces DynamoDB costs
- Can scale up or scale out

## Traditional Cache vs DAX

- DAX abstracts caching logic away from the application code
- Reduces application code complexity

### Traditional cache (Redis)

```ts
// Traditional cache (Redis or in‑memory)
const redis = require("redis");
const { DynamoDBClient, GetItemCommand } = require("@aws-sdk/client-dynamodb");

const redisClient = redis.createClient();
const dynamo = new DynamoDBClient({ region: "us-east-1" });

async function getUser(userId) {
  const cacheKey = `user:${userId}`;

  // 1. Check cache
  const cached = await redisClient.get(cacheKey);
  if (cached) {
    return JSON.parse(cached);
  }

  // 2. Fetch from DynamoDB
  const result = await dynamo.send(
    new GetItemCommand({
      TableName: "Users",
      Key: { userId: { S: userId } },
    }),
  );

  const user = result.Item;

  // 3. Write to cache
  await redisClient.set(cacheKey, JSON.stringify(user), { EX: 60 });

  return user;
}
```

### With DAX

```js
// With DAX
const AmazonDaxClient = require("amazon-dax-client");
const AWS = require("aws-sdk");

// DAX cluster endpoint
const dax = new AmazonDaxClient({
  endpoints: ["my-dax-cluster.abc123.clustercfg.dax.use1.amazonaws.com:8111"],
  region: "us-east-1",
});

// Pass the DAX client as the service; the DocumentClient API is unchanged
const dynamo = new AWS.DynamoDB.DocumentClient({ service: dax });

async function getUser(userId) {
  const result = await dynamo
    .get({ TableName: "Users", Key: { userId } })
    .promise();

  return result.Item;
}
```

## Architecture

- Deployed within a VPC
- Can be deployed to multiple Availability Zones (AZs)
- Cluster has 1 primary node and multiple read replicas
- Each node runs in a different AZ
- Accessed via an endpoint

## Node Roles

- Primary node handles reads/writes
- Primary node propagates changes to the read replicas
- Read replicas handle reads

## Caches

### Item cache

- Holds results of GetItem and BatchGetItem
- Cache key is the item's full primary key: partition key, plus sort key if the table has one

### Query cache

- Holds results of Query and Scan operations
- Parameters used in the query are stored as the cache key

## Write and Cache-Miss Behavior

- Uses a write-through caching strategy
- Data is written to DynamoDB, then to the cache
- On a cache miss, DAX fetches the data from DynamoDB. DAX then writes the fetched data to the primary node and propagates it to the read replicas

## When to Use DAX

- Read-heavy workloads
- Workloads that repeatedly access the same items

## When Not to Use DAX

- Not suitable for applications that require strongly consistent reads
- Not suitable for write-heavy workloads
