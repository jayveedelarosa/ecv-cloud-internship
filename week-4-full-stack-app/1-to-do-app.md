# To-Do App

I built a website where people can register, log in, and manage to-do items.

## Goal

I wanted a working website with user accounts and saved to-do items.

## Diagram

![Diagram of a frontend app connected to Cognito for login and registration, and to API Gateway. API Gateway passes requests to three Lambda functions, which create, list, and show to-do items in a DynamoDB table.](images/architecture-1.png)

*The website uses Cognito for accounts and sends to-do requests through API Gateway to three functions.*

## Tools used

- **React:** builds the website's pages
- **Vite:** prepares the website's code for browsers
- **AWS Amplify library:** connects the website to AWS
- **Cognito:** manages user accounts and logins
- **API Gateway:** receives requests and passes them to the code
- **Lambda:** runs code without a server to manage
- **DynamoDB:** a managed AWS database
- **Serverless Framework:** deploys serverless projects
- **Python and JavaScript:** programming languages
- **Postman:** an app for testing APIs (how apps talk to each other)

## What I built

The training set the requirements. I built the website and the backend.

The React website has pages to register, confirm an email, log in, list to-dos, add one, and view one. Cognito handles accounts, so the app never stores passwords itself.

The backend (the part users do not see) has three Python functions, and DynamoDB stores the items. The functions could only add and read items in their own table.

I tested the backend on its own first. Then I tested the full flow, from registration to viewing an item.

## Problem I solved

Signed-out visitors should not see the to-do pages. The website checks for a signed-in user before showing them and sends everyone else to the login page.

This check protects the pages, not the API behind them. The next project adds that protection.

## What I learned

I learned that testing the backend before building the website makes problems easier to find.

## What I would improve

I would let users edit, complete, and delete items.

---

[Week overview](README.md) | [Next: Secure API](2-secure-api.md)
