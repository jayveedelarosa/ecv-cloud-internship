# Product API

I built an API (a way for apps to talk to each other) that manages products without a server to run.

## Goal

I wanted other apps to be able to create and manage products without me running a server.

## Diagram

![Diagram of an API client sending an HTTPS request to API Gateway, which passes it to Lambda functions. The functions use a products table and a stock history table, and send logs to CloudWatch.](images/architecture-1.png)

*A request goes through API Gateway to a Lambda function, which reads or saves data in DynamoDB.*

## Tools used

- **Lambda:** runs code without a server to manage
- **API Gateway:** receives requests and passes them to the code
- **DynamoDB:** a managed AWS database
- **CloudFormation:** creates AWS resources from code
- **CloudWatch:** AWS logs and monitoring
- **Serverless Framework:** a tool for deploying serverless projects
- **Python:** the programming language
- **Postman:** an app for testing APIs

## What I built

The API can create, list, view, update, and delete products, and add stock. The training provided starter code for creating and listing products. I extended it with viewing, updating, deleting, and stock tracking.

DynamoDB stores the products and a separate stock history. Viewing a product adds up its stock history to show the current total.

I first made the products table by hand. Later I defined it in code with CloudFormation, so it is created with the rest of the project.

I also tested asking for a product that does not exist. The API returns a clear "not found" answer.

## Problem I solved

Listing products failed. The CloudWatch logs showed that Python could not turn DynamoDB's decimal numbers into JSON (a common text format for data). Following the training guidance, I added code to convert them, and it worked.

## What I learned

I learned that when there is no server to connect to, logs are the first place to look.

## What I would improve

- Check product details before saving them.
- Load long product lists in pages.

---

[Week overview](README.md) | [Next: Bulk upload and tracking](2-bulk-upload-and-tracking.md)
