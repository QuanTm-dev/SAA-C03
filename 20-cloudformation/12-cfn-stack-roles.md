# CloudFormation Stack Roles

## Default permission behavior

- By default, CloudFormation uses the permissions of the user creating or updating the stack
- The user needs permissions to create, update, or delete the stack
- The user also needs permissions on the physical resources the stack manages

## Problem stack roles solve

- Users sometimes need to create or update stacks without full permissions on the underlying physical resources

## Stack role

- An IAM role that CloudFormation assumes when executing stack operations
- Lets users create or update stacks while their permissions on the underlying resources stay restricted

## Passing a stack role to CloudFormation

- The caller needs the PassRole permission
- The caller also needs the permissions required to create or update the stack
