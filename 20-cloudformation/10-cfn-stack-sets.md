# CloudFormation StackSets

## Overview

- CloudFormation feature for deploying and managing infrastructure across multiple regions and multiple accounts from a single location

## Core concepts

- StackSet: container for stack instances
- Stack instance: reference to a stack in a target account and Region
- Each stack belongs to one account and one region

## Accounts

- Admin account: the account that creates and manages the StackSet
- Target account: the account where the stack instance and the stack itself are deployed

## Permissions

- A StackSet assumes a self-managed or service-managed role to deploy stack instances in target accounts

### Self-managed role

- Created manually by users in the target accounts

### Service-managed role

- Service-managed role is a service-linked role
- Created automatically by CloudFormation in the target accounts

## Deployment controls

- Concurrent accounts: maximum number of accounts deployed to at the same time
  - Example: 100 accounts with a limit of 10 deploys 10 at a time until all 100 are done
- Failure tolerance: maximum number of accounts that can fail before CloudFormation stops the deployment

## Stack retention

- Retain Stack: when set to true, removing a stack instance from a StackSet does not delete the stack in the target account

## Use cases

- Enable AWS Config across a large number of accounts
- Create AWS Config rules (e.g. MFA, EBS encryption) across multiple accounts and regions
- Create IAM roles for cross-account access across multiple accounts
