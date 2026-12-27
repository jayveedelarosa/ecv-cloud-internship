# Week 1: AWS Networking

I was a cloud engineer intern at eCloudValley Philippines. In Week 1, I built five architectures on AWS (Amazon's cloud platform). Each one builds on the one before it, from a secure website to an app that scales and reaches its data privately.

I built everything by hand in the AWS website. Terraform (a tool that creates cloud resources from code) came later, in Week 3.

The training provided the goals, guidance, and the sample Flask app. I built, configured, and tested each architecture.

## The finished system

![Diagram of the finished Week 1 system. End users reach a load balancer through a custom domain over HTTPS. It sends traffic to an Auto Scaling group of one to five private app servers. The servers reach S3 and DynamoDB through private endpoints. An admin connects through a jumpbox, and images load straight from S3.](images/finished-system.png)

*All five projects working together.*

## Projects

| Project | What I built | Problem I solved |
|---|---|---|
| [1. Secure two-tier website](1-secure-two-tier-website.md) | A website with its servers hidden from the internet | A missing rule blocked web traffic |
| [2. Real application](2-real-application.md) | A product app that saves data, using a provided sample app | The server had no permission to save |
| [3. Image upload](3-image-upload.md) | Photo uploads for each product | The app reads its storage setting only at startup |
| [4. Auto scaling](4-auto-scaling.md) | A group of one to five servers that follows demand | New servers had to work without manual setup |
| [5. Private access](5-private-access.md) | A private path to storage and the database | Traffic was leaving the private network |

## Skills used

- **Networking:** VPC, route tables, gateway endpoints, Application Load Balancer, Route 53
- **Servers and scaling:** EC2, Auto Scaling, AMI, launch templates, CloudWatch, Linux
- **Storage and data:** S3, DynamoDB
- **Security:** IAM, Certificate Manager
- **Running an app:** Nginx, Flask, Gunicorn, systemd

## Project status

These projects are no longer running. The servers were removed after the training to avoid costs.

[Start with project 1: Secure two-tier website](1-secure-two-tier-website.md)
