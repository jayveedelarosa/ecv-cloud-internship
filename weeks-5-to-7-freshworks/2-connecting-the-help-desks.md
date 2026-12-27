# Connecting the Help Desks

I connected the two help desks, so customer support and IT can work on the same issue together.

## Goal

I wanted customer support and IT to share an issue without retyping it.

## Diagram

![Diagram with two flows. In the first, a customer reports a website problem to the support desk, which shares a linked case and synced replies with the IT help desk, and the right IT team is assigned automatically. In the second, a manager's onboarding request starts three steps in order: access, equipment, and a welcome email. The access step also creates a staged test account.](images/project-2.png)

*A customer issue becomes a linked IT case, and one request starts the onboarding steps.*

## Tools used

- **Freshdesk Omni:** the customer help desk
- **Freshservice:** the IT help desk
- **Workflow Automator:** runs actions automatically when something happens
- **JumpCloud:** manages user accounts

## What I built

The training program provided the scenario and requirements. I did the setup and testing.

The first part follows a customer's issue. When it needs IT, a support agent can turn the ticket (a saved request) into a linked IT case. The details carry over, replies stay in sync, and a rule sends the case to the right IT team. Tickets are shared among available agents based on workload and skill, and late ones trigger alerts.

The second part follows onboarding (getting a new hire ready to work). One request starts the steps in order: access, equipment, then a welcome email. The access step also creates a staged test account in JumpCloud. Staged means prepared but not yet active.

Changes to IT systems follow set approval steps.

## Problem I solved

An older rule did the same job as my new rule, so a passing test could not prove which one worked. I turned the older rule off during the test and checked the activity log (a record of what ran). Then I turned the older rule back on.

## What I learned

I learned to test one thing at a time and use the activity log as proof.

## What I would improve

I would keep a simple map of all the rules to spot overlaps early.

---

[Previous: Setting up two help desks](1-setting-up-two-help-desks.md) | [Week overview](README.md) | [Next: AI onboarding assistant](3-ai-onboarding-assistant.md)
