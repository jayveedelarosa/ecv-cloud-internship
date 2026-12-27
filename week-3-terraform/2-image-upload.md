# Image Upload

I added photo uploads to the app using only Terraform changes.

## Goal

I wanted users to add a photo to each product. I also wanted to make every change in Terraform (a tool that creates cloud resources from code), not by hand.

## Diagram

![Diagram of end users reaching a server, where Nginx passes requests to a Flask app. The app uses an S3 bucket for image uploads and a DynamoDB table. A laptop creates the server and keeps the Terraform state file in a separate S3 bucket.](images/architecture-2.png)

*The app saves photos in S3 and product details in DynamoDB.*

## Tools used

- **Terraform:** creates cloud resources from code
- **S3:** AWS file storage
- **IAM:** controls who and what can use AWS services
- **EC2:** virtual servers
- **DynamoDB:** a managed AWS database
- **Flask:** a Python tool for building web apps
- **Git:** saves the history of code changes

## What I built

The sample app already included the upload code. I added the storage, permissions, and settings in Terraform.

I created an S3 bucket (a storage container for files) for the product photos. The public could only view the photos, and the server had permission to upload them. The app receives the bucket setting when it starts.

I tested it in two ways:

- A product without a photo was saved.
- A product with a photo showed its image link.

## Problem I solved

The startup script, which sets up the app, runs only when a server is first created. Changing the script did not affect the server that already existed. I had Terraform replace the server so the new settings applied.

## What I learned

I learned that some changes update a server, while others need a new one.

## What I would improve

I would keep the bucket private and serve the images through CloudFront (the AWS content delivery service).

---

[Previous: Web app with Terraform](1-web-app-with-terraform.md) | [Week overview](README.md) | [Next: Reusable modules](3-reusable-modules.md)
