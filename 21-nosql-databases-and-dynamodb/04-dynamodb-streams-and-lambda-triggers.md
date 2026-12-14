# DynamoDB Streams & Lambda Triggers

## Stream basics

- Captures item-level changes made to a DynamoDB table
- Stores changes chronologically in a stream
- Retains stream records for up to 24 hours
- Uses Kinesis Streams under the hood
- Must be enabled on a per-table basis
- Records Insert, Update, and Delete operations.

## View types

- Define what information is written to the stream for each change
- KEYS_ONLY: only the key attributes of the modified item
- NEW_IMAGE: the entire item as it appears after modification
- OLD_IMAGE: the entire item as it appeared before modification
- NEW_AND_OLD_IMAGES: both the new and old images of the item

## Lambda integration

- Lambda can consume DynamoDB Streams to act as a serverless database trigger

## Lambda trigger use cases

- Reporting and analytics
- Data aggregation, e.g. counting the number of items in a table
- Messaging and notifications, e.g. sending an email when a new item is added
