# Web App with Terraform

I created a working web app from code instead of clicking through the AWS website.

## Goal

I wanted code to create everything the app needs, so I would not have to set up each part by hand.

## Diagram

![Diagram of a laptop using Terraform to create a server, with the state file kept in an S3 bucket. End users reach the server, where Nginx passes requests to a Flask app. The app uses a DynamoDB table, and the server has an IAM role.](images/architecture-1.png)

*Terraform creates the server, and visitors reach the app through Nginx.*

## Tools used

- **Terraform:** creates cloud resources from code
- **EC2:** virtual servers
- **S3:** AWS file storage
- **DynamoDB:** a managed AWS database
- **IAM:** controls who and what can use AWS services
- **Nginx:** web server software
- **Flask:** a Python tool for building web apps
- **Git:** saves the history of code changes

## What I built

The training provided the starter Terraform code and the sample Flask app. I configured, deployed, and tested them.

Terraform creates the server, firewall rules, SSH key (used to connect to the server securely), database table, and permissions. A startup script installs the app and Nginx when the server is first created.

Terraform keeps a record of what it built, called the state file. I stored that record in S3.

I also kept the app's permissions small. It could only add and read products in its own table.

## Problem I solved

The server was running, but the website did not load. The security group (a firewall around the server) existed, but it was not attached to the server. Following the training guidance, I attached it and the site loaded.

## What I learned

I learned that creating a resource is not enough. It must also be connected to the resource that needs it.

## What I would improve

I would limit SSH access to approved addresses.

---

[Week overview](README.md) | [Next: Image upload](2-image-upload.md)
