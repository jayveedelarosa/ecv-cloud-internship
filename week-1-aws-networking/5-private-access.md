# Private Access

I let private servers reach S3 (AWS file storage) and DynamoDB (an AWS database) without using the internet.

## Goal

The app needs S3 for photos and DynamoDB for product details. I wanted the private servers to reach both without an internet connection.

## Diagram

![Two diagrams side by side. On the left, a private server reaches DynamoDB and S3 through VPC endpoints. On the right, the earlier design sends the same traffic through a NAT gateway and an internet gateway.](images/architecture-5.png)

*The final design is on the left. The design before the change is on the right.*

## Tools used

- **VPC gateway endpoints:** private paths from a network to S3 or DynamoDB
- **S3:** stores the product photos
- **DynamoDB:** stores the product details
- **Route tables:** decide where network traffic goes

## What I built

I added one gateway endpoint for S3 and one for DynamoDB. I then removed the private servers' route to the internet.

I tested the result in three ways:

- A normal internet request timed out, as expected.
- S3 and DynamoDB still worked.
- A full product upload with a photo also worked.

Together, these tests showed that the servers had no internet access but the app still worked.

## Problem I solved

Traffic to AWS services was leaving the private network through the NAT gateway (the service that lets private servers reach the internet). That path also adds cost. The endpoints gave this traffic a private path instead.

## What I learned

I learned to test before and after a change to prove what it did.

## What I would improve

I would limit the endpoint policies (the rules for what an endpoint can be used for) instead of allowing full access.

---

[Previous: Auto scaling](4-auto-scaling.md) | [Week overview](README.md)
