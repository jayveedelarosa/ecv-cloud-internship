# Week 2: Serverless

This was Week 2 of my cloud engineer internship at eCloudValley Philippines. I built the backend (the part of an app users do not see) of a warehouse product system. Each project builds on the one before it.

Serverless means AWS (Amazon's cloud platform) runs the servers, so I only manage the code and settings. Week 1 used servers I managed myself. Week 2 did not.

The training provided starter code and guidance. I extended it, deployed it, tested it, and fixed the problems described here.

## The main system

![Diagram of an API client sending an HTTPS request to API Gateway, which passes it to Lambda functions. The functions use a products table and a stock history table, and send logs to CloudWatch.](images/architecture-1.png)

*The product API, which the other two projects build on.*

## Projects

| Project | What I built | Problem I solved |
|---|---|---|
| [1. Product API](1-product-api.md) | An API (a way for apps to talk to each other) that manages products and stock | Listing products failed because of a number format |
| [2. Bulk upload and tracking](2-bulk-upload-and-tracking.md) | File uploads that add or remove many products, plus a record of new ones | A leftover link to a deleted queue blocked a deployment |
| [3. Offline version](3-offline-version.md) | A local setup for testing the API on my laptop | Requests timed out because the app did not know it was offline |

## Skills used

- **Serverless:** Lambda, API Gateway, SQS
- **Storage and data:** DynamoDB, S3
- **Infrastructure as code (creating cloud resources from code):** CloudFormation, Serverless Framework
- **Monitoring:** CloudWatch
- **Code and testing:** Python, Node.js, Postman, Serverless Offline, DynamoDB Local

[Start with project 1: Product API](1-product-api.md)
