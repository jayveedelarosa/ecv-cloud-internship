# AI Onboarding Assistant

I built an AI assistant that helps managers check and start a new hire's onboarding (getting them ready to work).

## Goal

I wanted managers to ask about onboarding in plain language.

## Diagram

![Diagram of a manager asking an AI assistant, which can check status, start onboarding after confirming, or follow up with a task if a step is overdue. All three connect to the IT help desk. A separate path says no to an unknown person or unrelated question.](images/project-3.png)

*The assistant can do three things, and it says no when there is nothing to act on.*

## Tools used

- **Freddy AI Agent Studio:** builds AI assistants
- **Freshservice:** the IT help desk
- **Workflow Automator:** runs actions automatically
- **Freshservice API:** a way for tools to exchange data

## What I built

The training program assigned the use case. I built the assistant and tested it.

It checks onboarding status and starts a new request after confirming with the manager. It creates a task for the equipment team only when a step is overdue.

I tested it with on-time, late, and completed onboarding. I also tried a person who does not exist and unrelated questions. When there was nothing to act on, it had to say no and create nothing.

I then released it on the training help desk's support website and tested it again there.

## Problem I solved

The ticket search could not search by the new hire's name. I built a rule that labels each onboarding ticket with the name, then had the assistant search by that label.

I also fixed how it handled late tickets. My first version moved a late ticket to another team, which took it from the team that owned it. Now it adds a task for the other team instead.

## What I learned

I learned that an assistant that can create real tasks must know when to say no.

## What I would improve

I would handle misspelled names and two people with the same name.

---

[Previous: Connecting the help desks](2-connecting-the-help-desks.md) | [Week overview](README.md)
