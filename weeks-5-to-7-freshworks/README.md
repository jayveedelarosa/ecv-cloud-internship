# Weeks 5 to 7: Freshworks

These were Weeks 5 to 7 of my cloud engineer internship at eCloudValley Philippines. After four weeks of AWS (Amazon's cloud platform), I moved to Freshworks, a set of tools companies use to handle support requests.

I built a support system for a fictional retailer. It has one help desk for customers and one for employees who need IT help. Each week built on the last. First I set up both desks, then I connected them, and last I added an AI assistant.

The training program provided the scenario and requirements. I did the setup, testing, and documentation.

## The finished system

![Diagram of customers contacting a customer support desk and employees contacting an IT help desk. The two desks share linked cases and replies. Managers ask an AI onboarding assistant, which checks, starts, and follows up on onboarding in the IT help desk.](images/finished-system.png)

*Two connected help desks, with an AI assistant for onboarding (getting a new hire ready to work).*

## Projects

| Project | What I built | Problem I solved |
|---|---|---|
| [1. Setting up two help desks](1-setting-up-two-help-desks.md) | One place for customers to ask for help and one for employees | A sorting rule that works once can still catch the wrong requests |
| [2. Connecting the help desks](2-connecting-the-help-desks.md) | Linked cases between the desks, and onboarding that starts from one request | An older rule did the same job, so a passing test could not show which rule worked |
| [3. AI onboarding assistant](3-ai-onboarding-assistant.md) | An assistant that answers managers' questions about onboarding | The ticket search could not search by the new hire's name |

## The hardest part

The hardest part was time. I had to finish before my next school year started, so I planned my work around the most important parts first.

## Skills used

- **Help desks:** Freshdesk Omni, Freshservice
- **Automation:** Workflow Automator, Freshservice API
- **AI assistant:** Freddy AI Agent Studio
- **User accounts:** JumpCloud
- **Working methods:** testing, documentation, planning by priority

[Start with project 1: Setting up two help desks](1-setting-up-two-help-desks.md)
