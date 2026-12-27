# Capstone: Intern Support Desk

I built a support portal where people request cloud access or cleanup, a person approves it, and automation does the work.

## Goal

Interns need cloud access that changes every training week. When the work is done, their cloud resources should be removed.

Setting up access and changing permissions took repeated manual work, and cleanup depended on manual reminders. We wanted one place to request these things, with a person approving each request before anything happens.

## My part

This was a two-person project. My teammate, [Kryss Anne Decena](https://www.linkedin.com/in/kryss-anne-decena-bb997b256/), worked on the Freddy AI part. This page covers my part.

I built the support portal, the three automated workflows, the two AWS Lambda functions, and the access rules.

## Diagram

![Diagram of a facilitator and an intern sending requests through a support portal in Freshservice. A person approves each request, then a workflow runs the steps in AWS through ready-made connectors and two Lambda helpers. The result is saved in a request record. A dashed box marks my teammate's part.](images/architecture.png)

*Nothing changes in AWS until a person approves the request.*

## Tools used

- **Freshservice:** request forms, approvals, and records
- **Workflow Automator:** runs the steps after approval
- **AWS Lambda:** runs small pieces of code when needed
- **AWS IAM:** controls who can do what in AWS
- **Python:** the language used for the Lambda functions

## What I built

The portal has three request forms, and each one starts its own workflow after approval.

![Diagram of three flows: give access, update permissions, and clean up. Each one starts with a request, waits for approval, runs its steps, and saves a record. The first two repeat their steps for each intern. Cleanup removes servers, a load balancer, and a NAT gateway.](images/request-flows.png)

*Three kinds of request, all following the same pattern.*

**Give access:** One approved request sets up every intern in the group. In the first week, each intern gets a user account that works in one assigned AWS region (a geographic area where AWS runs). The account also has a limit on what it can ever do. Later weeks add only what that week needs.

**Update permissions:** One approved request updates each intern's permissions. The old version is kept, and the reason for the change is saved.

**Clean up:** An intern lists the resources to remove. After approval, the workflow removes them in a safe order.

Interns cannot open the forms meant for facilitators.

Ready-made connectors handled part of the AWS work. I built the two Lambda functions for the tasks they could not do.

## Problem I solved

One request had to set up several interns, each with their own AWS region. But inside the repeating step, the workflow gave me each person's record as one long block of text. I could not pick out the region directly.

I printed the raw data to see what was there. Then I used text filters to pull out the username and region. In one run, two interns got one region and the third got a different one.

## Result

This was a working demo in my own AWS account, tested with three test interns. It was not used by real interns.

I tested access requests for the first two training weeks. Permission updates also worked with the test interns. I tested cleanup on [Week 1, project 1](../week-1-aws-networking/1-secure-two-tier-website.md), where one approval removed eight resources that cost money.

We presented the project at the end of the internship.

## What I learned

I learned that automation needs clear limits, a person who approves, and a record of what happened.

## What I would improve

- Extend cleanup to the other projects.
- Create the intern's help desk record and AWS user account in one step. Our mentor suggested this, and I would build it next.

---

[Previous: Weeks 5 to 7 overview](../weeks-5-to-7-freshworks/README.md)
