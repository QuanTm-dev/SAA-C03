# CloudFormation Custom Resources

## Purpose

- Run custom logic during CloudFormation stack operations
- Used for functionality CloudFormation doesn't natively support
- Used when extra provisioning or configuration steps are required

## Example Use cases

- Populate an S3 bucket during stack creation
- Call an external API and use the returned data in the template
- Manage third-party resources
- Perform cleanup on deletion

## How it works

- Declare the custom resource in the template and provide a service token
- Service token is the ARN of the endpoint that receives requests
- CloudFormation sends Create, Update, and Delete events to the endpoint
- Endpoint handler performs the required logic
- Handler sends a response back to CloudFormation
- Response may include Data attributes
- Reference returned Data attributes in the template with `!GetAtt`

## Endpoint implementations

- AWS Lambda function
- Amazon SNS topic
