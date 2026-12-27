# Image Upload

I let users add a photo to each product, with photos and product details stored in separate services.

## Goal

The product app could already save text details. I wanted users to add a photo to each product too.

## Diagram

![Diagram of end users reaching a private app server through a load balancer. The app saves images to an S3 bucket and product details to a DynamoDB table. A dashed line shows images loading straight from S3 to the users.](images/architecture-3.png)

*The app saves photos and details in separate services, and browsers load photos straight from S3.*

## Tools used

- **S3:** AWS file storage
- **DynamoDB:** a managed AWS database
- **IAM:** controls who and what can use AWS services
- **EC2:** virtual servers
- **Flask:** a Python tool for building web apps

## What I built

The sample app, provided for the training, already included the code for photo uploads. I set up the storage, permissions, and settings that made it work. Photos go to an S3 bucket (a storage container for files). DynamoDB keeps the product details and the link to each image.

Browsers load images straight from S3. The app server does not have to send them, so it does less work.

I also limited who could do what. The public could only view images. Only the server could upload them, using permissions limited to that one bucket.

## Problem I solved

The app needed to know which bucket to use, but it reads that setting only when it starts. Adding the setting was not enough on its own, so I restarted the app and then tested a real photo upload.

## What I learned

I learned to store files and data in the service made for each. S3 is made for files, and DynamoDB is made for data.

## What I would improve

I would keep the bucket private and serve the images through CloudFront (the AWS content delivery service).

---

[Previous: Real application](2-real-application.md) | [Week overview](README.md) | [Next: Auto scaling](4-auto-scaling.md)
