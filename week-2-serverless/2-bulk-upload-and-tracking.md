# Bulk Upload and Tracking

I let one file add or remove many products, and kept a record of new products without slowing down the API.

## Goal

I wanted to add or remove many products at once, and keep a record of new ones without slowing down the API (how other apps reach the system).

## Diagram

![Two diagrams. Top: a CSV file in S3 starts a function that creates or deletes products. Bottom: a new product is recorded in S3 through an SQS queue and counted on a CloudWatch dashboard.](images/architecture-2.png)

*Top: a CSV file creates or deletes products. Bottom: new products are recorded and counted.*

## Tools used

- **S3:** AWS file storage
- **Lambda:** runs code without managing servers
- **SQS:** holds messages until read
- **DynamoDB:** a managed AWS database
- **CloudWatch:** AWS logs and monitoring
- **CloudFormation:** creates AWS resources from code
- **Serverless Framework:** deploys serverless projects
- **Python:** programming language

## What I built

The training provided starter code for the file upload and queue steps. I added the bulk delete feature.

**Bulk upload:** Uploading a CSV file (a table saved as text) to S3 starts a Lambda function automatically. One folder creates products and another deletes them. One test file created three products, and a second deleted only the two it listed.

**Tracking:** When a product is created through the API, a message goes to an SQS queue. A second function reads it and saves a CSV record to S3. The API also writes a log entry, which CloudWatch counts and shows on a dashboard.

## Problem I solved

I deleted a handmade queue and recreated it in code. The deployment failed because the old link between the queue and the function was still there. I removed the leftover link and deployed again, and it worked.

## What I learned

I learned that deleting one AWS resource does not always remove what was connected to it.

## What I would improve

- Check each CSV row before saving it.
- Add a separate queue for failed messages.

---

[Previous: Product API](1-product-api.md) | [Week overview](README.md) | [Next: Offline version](3-offline-version.md)
