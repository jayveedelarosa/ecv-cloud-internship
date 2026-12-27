# Secure API

I protected the backend itself, so only signed-in users can reach it and each one sees only their own items.

## Goal

I wanted to protect the backend (the part of an app users do not see), not only the website pages.

## Diagram

![Diagram of a frontend app connected to Cognito for login and registration, and to API Gateway for to-do requests. A dashed arrow labeled "Checks login" goes from API Gateway to Cognito. API Gateway passes requests to three Lambda functions, which use a DynamoDB table.](images/architecture-2.png)

*API Gateway checks each login with Cognito before any function runs.*

## Tools used

- **Cognito:** manages user accounts and logins
- **API Gateway:** receives requests and passes them to the code
- **Lambda:** runs code without a server to manage
- **DynamoDB:** a managed AWS database
- **Serverless Framework:** deploys serverless projects
- **Python:** programming language
- **Postman:** an app for testing APIs

## What I built

The training set the goal. I made the changes and tested them.

API Gateway now checks each request with Cognito before any code runs. Each to-do item is saved with its owner's ID, and users only receive their own items.

I tested the result in three ways:

- A request without a login was rejected.
- The same request with a valid login worked.
- A second user could not see the first user's items.

## Problem I solved

Hiding a page does not protect the data behind it. In the first version, requests sent straight to the API (how the website talks to the backend) skipped the website's login check. I added the check to the API itself.

## What I learned

I learned that security belongs in the backend, because the website can be bypassed.

## What I would improve

I would organize the table by user, so finding one person's items stays fast as the data grows.

---

[Previous: To-do app](1-to-do-app.md) | [Week overview](README.md) | [Next: Public website and firewall](3-public-website-and-firewall.md)
