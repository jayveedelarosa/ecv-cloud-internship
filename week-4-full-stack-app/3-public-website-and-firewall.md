# Public Website and Firewall

I put the website online over HTTPS and added a firewall that filters harmful requests to the API.

## Goal

I wanted to open the website to the public and filter harmful requests to the API (how the website talks to the backend).

## Diagram

![Diagram of the full app. The frontend app, shown with S3 and CloudFront, connects to Cognito and API Gateway. API Gateway, shown with WAF, checks logins with Cognito and passes requests to three Lambda functions and a DynamoDB table.](images/architecture-3.png)

*The full app, with S3 and CloudFront for the website and AWS WAF for the API.*

## Tools used

- **S3:** AWS file storage
- **CloudFront:** the AWS content delivery service
- **AWS WAF:** a web application firewall
- **API Gateway:** receives requests and passes them to the code
- **Cognito:** manages user accounts and logins
- **React:** builds the website's pages
- **Postman:** an app for testing APIs

## What I built

The training set the goal. I deployed the website, set up the firewall, and tested both.

The finished website files are stored in S3. CloudFront delivers them over HTTPS, which encrypts the visitor's connection. AWS WAF checks requests before they reach the API.

A request containing a harmless test script was blocked. The same request without the script worked.

## Problem I solved

The website is a single-page app (one page that changes its content). Addresses such as one to-do's page do not exist as real files, so opening one directly would return an error. I set CloudFront to return the main page, which then shows the right content.

S3 website hosting also supports only HTTP, which is not encrypted. I set CloudFront to connect to it that way, while visitors still use HTTPS.

## What I learned

I learned to test that a firewall blocks bad requests and still allows normal ones.

## What I would improve

- Keep the bucket (the S3 storage container) private, so visitors can only use CloudFront.
- Create these parts from code.

---

[Previous: Secure API](2-secure-api.md) | [Week overview](README.md)
