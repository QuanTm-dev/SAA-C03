# CloudFormation cfn-hup

## The problem: cfn-init runs only once

- cfn-init runs only once, at instance launch
- Updating the CloudFormation stack and the resource metadata does not cause cfn-init to run again

## What cfn-hup does

- Daemon that runs on the instance
- Periodically checks the resource metadata for changes
- Runs configurable actions when it detects a change
- A common action is re-running cfn-init

## Setup requirements

- cfn-hup needs to be installed and configured on the instance.
