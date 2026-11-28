# AWS Serverless Visitor Counter

A serverless visitor counter for my static portfolio site. Every page load calls an API that increments a counter in DynamoDB and returns the new count.

**Live site:** https://difzpthtumnoc.cloudfront.net

## Architecture

```
Browser -> CloudFront -> S3 (static site)
Browser -> API Gateway (HTTP API, GET /count) -> Lambda (Python) -> DynamoDB
```

## Services used

- Amazon S3 and CloudFront: static site hosting and delivery
- API Gateway (HTTP API): public GET /count endpoint
- AWS Lambda (Python 3.12): updates and returns the count
- Amazon DynamoDB (on-demand): stores the visitor count
- IAM: execution role for the Lambda function

## How it works

1. The page runs a small JavaScript fetch call to the API.
2. API Gateway triggers the Lambda function.
3. Lambda atomically adds 1 to the counter in DynamoDB and returns it as JSON.
4. The page displays the number.

## Security

- Least privilege: the Lambda role only allows dynamodb:UpdateItem on this one table.
- CORS is enabled on the API so the browser can call it.

## What I learned

- Debugging a Lambda syntax error and IAM policy JSON errors
- Why browsers block cross-origin calls (CORS) and how to configure it
- Invalidating the CloudFront cache after updating the site

## Next improvements

- Define the infrastructure with Terraform
- Deploy automatically with GitHub Actions (CI/CD)
- Restrict CORS to my CloudFront domain only
