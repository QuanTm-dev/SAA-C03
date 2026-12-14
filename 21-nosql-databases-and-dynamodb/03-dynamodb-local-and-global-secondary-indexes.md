# DynamoDB Secondary Indexes

## Purpose

- Improve performance of data retrieval operations
- Two types exist: Local Secondary Index (LSI) and Global Secondary Index (GSI)
- Query limitation: Query works on only 1 PK and optionally 1 SK
- Provide an alternative view of table data by choosing another attribute as PK or SK
- Mental model: an index is an alternative view of the table
- Create an index when the base table needs an access pattern on a different PK or SK attribute

## Projections

- Projections control which attributes are available when querying the index
- Three projection types apply to both LSI and GSI:
  - KEYS_ONLY: only the PK and SK are projected into the index
  - INCLUDE: a specified list of non-key attributes is projected into the index
  - ALL: all attributes from the base table are projected into the index

## Projection Trade-offs

- Choose projections carefully, since they can eat up capacity
- An unprojected attribute needed later must be fetched later, which is expensive

## Sparse Indexes

- Items missing the attribute(s) used as the index key (PK or SK) are not included in the index
- Example: an index on "email" excludes any item without an "email" attribute

## Local Secondary Indexes (LSI)

- Provide an alternative view using a different SK while keeping the same PK
- Must be created at the same time as the table
- Limit of 5 LSIs per table
- Share the same RCU and WCU as the base table

## Global Secondary Indexes (GSI)

- Provide an alternative view using a different PK and SK
- Can be created at any time, even after the table is created
- Limit of 20 GSIs per table
- Have their own RCU and WCU, separate from the base table

### GSI Consistency

- Eventually consistent by default
- Replication to the GSI is asynchronous
- Reading from a GSI risks returning stale data

## Choosing Between LSI and GSI

- Default to GSI
- Use LSI only when strong consistency is required
