# DynamoDB - Operations, Consistency and Performance

## Capacity modes

- There are 2 different capacity modes in DynamoDB. Check the [DynamoDB Architecture](01-dynamodb-architecture.md) page for more details.

### On-demand capacity mode

- Suited to unpredictable workloads
- Suited to minimizing administrative overhead
- More expensive than provisioned capacity mode
- Priced per million read or write request units

### Provisioned capacity mode

- Suited to predictable workloads
- Saves money compared to on-demand capacity mode
- Every operation consumes at least 1 RCU/WCU
- Item sizes below the minimum round up to it: 1 KB for WCU, 4 KB for RCU
- Every table has a WCU and RCU burst pool
- Traffic exceeding provisioned capacity draws on the burst pool
- Requests are throttled once the burst pool is exhausted
- The burst pool holds 300 seconds of capacity

## Query

- Requires a partition key
- Optionally accepts a sort key condition (exact value or range)
- Reads all items that match the **key condition**
- RCU cost is based on the total size of all items read
- FilterExpression removes items from the results **after** reading
- FilterExpression **does not reduce** capacity consumed

## Scan

- Reads the entire table item by item
- Capacity is charged for **every item scanned**
- Capacity is charged even when only a subset is returned

## Replication

- A DynamoDB table has 1 leader node and 3 follower nodes
- The leader node handles both reads and writes
- Follower nodes handle reads only
- The replication process is as follows:

1. Leader node receives all writes
2. The leader confirms write completion once 2 of the 3 follower nodes confirm
3. The leader then replicates the data to the last follower node.

- Replication to followers is asynchronous
- Replication usually completes within milliseconds, assuming no faults
- Followers may not have the latest data immediately after a write

## Consistency models

- DynamoDB has 2 consistency models: Eventually Consistent and Strongly Consistent

### Eventually Consistent

- Easier to implement
- Scales better
- Lower cost
- Reads from any node
- Risk of stale data if replication is not complete
- Suitable when stale data is acceptable (e.g., social media feeds, product catalogs)

### Strongly Consistent

- More costly
- Less scalable
- Guarantees reads always return the latest data
- Reads always come from the leader node
- Suitable when stale data is not acceptable (e.g., financial transactions, inventory management)

## Capacity calculations

### WCU (Write Capacity Units)

- Example requirement: 10 items/second, average item size 2.5 KB
- Step 1. Divide item size by 1 KB → \(2.5 / 1 = 2.5\)
- Step 2. Round up → 3 WCU per item
- Step 3. Multiply by items per second → \(3 \times 10 = 30\) WCU

### RCU (Read Capacity Units)

- Example requirement: 10 items/second, average item size 2.5 KB
- Step 1. Divide item size by 4 KB → \(2.5 / 4 = 0.625\)
- Step 2. Round up → 1 RCU per item (strongly consistent)
- Step 3. Multiply by items per second → \(1 \times 10 = 10\) RCU (strongly consistent)
- Step 4. For eventual consistency, divide by 2 → \(10 / 2 = 5\) RCU

### Rounding Note

- RCU/WCU per item is rounded up because DynamoDB rounds up to the nearest whole number during cost calculation
- A 2.5 KB item consumes 3 WCU for writes
- A 2.5 KB item consumes 1 RCU for strongly consistent reads
- A 2.5 KB item consumes 0.5 RCU for eventually consistent reads, which rounds up to 1 RCU
