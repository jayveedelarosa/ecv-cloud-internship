# Week 4: Full Stack App

This was Week 4 of my cloud engineer internship at eCloudValley Philippines, and the last week of the AWS (Amazon's cloud platform) part. I built one full stack app (a website plus the backend behind it) and improved it in three stages.

First I built the app. Then I protected its API (how the website talks to the backend). Last, I put the website online and added a firewall.

The training set the requirements and provided guidance. I built the app, deployed it, and tested each stage.

## The finished system

![Diagram of the full app. The frontend app, shown with S3 and CloudFront, connects to Cognito and API Gateway. API Gateway, shown with WAF, checks logins with Cognito and passes requests to three Lambda functions and a DynamoDB table.](images/architecture-3.png)

*The full app, with login, a public website, and a firewall.*

## Projects

| Project | What I built | Problem I solved |
|---|---|---|
| [1. To-do app](1-to-do-app.md) | A website where people register, log in, and manage to-do items | Signed-out visitors should not see the to-do pages |
| [2. Secure API](2-secure-api.md) | A login check on the API, with items kept separate for each user | Requests sent straight to the API skipped the login check |
| [3. Public website and firewall](3-public-website-and-firewall.md) | A public HTTPS website, with a firewall in front of the API | Opening a to-do's address directly would return an error |

## Skills used

- **Website:** React, Vite, AWS Amplify library
- **Backend:** API Gateway, Lambda, Serverless Framework
- **Storage and data:** DynamoDB, S3
- **Security and delivery:** Cognito, AWS WAF, CloudFront
- **Code and testing:** Python, JavaScript, Postman

[Start with project 1: To-do app](1-to-do-app.md)
