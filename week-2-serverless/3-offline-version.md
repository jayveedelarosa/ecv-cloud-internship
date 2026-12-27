# Offline Version

I set up the API to run on my laptop, so I could test changes without deploying to AWS each time.

## Goal

I wanted to test the API (how other apps reach the system) without deploying to AWS after every change.

## Diagram

![Diagram of a laptop. A local API runs the same function code with a local database. A sample upload event goes to the bulk upload function.](images/architecture-3.png)

*The same API code runs on a laptop with a local database. A sample event tests the bulk upload function.*

## Tools used

- **Serverless Offline:** runs the API and functions on a laptop
- **DynamoDB Local:** a local copy of the AWS database
- **Serverless Framework:** deploys serverless projects
- **Python:** programming language
- **Node.js:** runs JavaScript tools
- **Postman:** an app for testing APIs

## What I built

I built a local setup that runs the same API and function code with a local copy of DynamoDB. The code checks where it is running. When offline, it uses the local database and skips the AWS-only steps.

I created, listed, and viewed products locally. I also tested the bulk upload function with a sample event (a test message that imitates a file upload).

This showed that the function received and read the event. It did not test the real file download from S3 (AWS file storage).

## Problem I solved

Requests timed out because the app did not know it was running offline. I passed the offline setting to the functions, and the requests worked.

I also fixed two smaller problems:

- The local database download failed because the tool used an outdated address, so I updated it.
- The tables were not created automatically, so I wrote a short Python script to create them.

## What I learned

I learned that local testing is faster, but it does not replace testing in AWS.

## What I would improve

- Run local versions of S3 and SQS (the AWS message queue) too.
- Add automated tests.

---

[Previous: Bulk upload and tracking](2-bulk-upload-and-tracking.md) | [Week overview](README.md)
