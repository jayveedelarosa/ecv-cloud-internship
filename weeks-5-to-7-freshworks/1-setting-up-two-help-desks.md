# Setting Up Two Help Desks

I set up one help desk for a fictional retailer's customers and another for its employees.

## Goal

I wanted to give customers and employees a clear place to ask for help, and to send each request to the right team.

## Diagram

![Diagram with two paths. Customers send a request by email or website, rules sort it, and it reaches the right support team. Employees use a request form, rules sort it, and it reaches the right IT team. Both teams have a clear response target and the full history of the request.](images/project-1.png)

*Both desks sort each request by type and send it to a team with a response target and the full history.*

## Tools used

- **Freshdesk Omni:** a help desk for customer support
- **Freshservice:** a help desk for IT teams

## What I built

The training program provided the scenario and requirements. I set up both desks and tested them.

Customers can ask for help through a branded support website or by email. Their request goes to a support team, which can use ready-made replies for common questions.

Employees use an IT request form that changes its questions based on what they need. Different kinds of IT work are handled separately, so a broken system is not treated like a request for something new. The desk also keeps equipment records.

On both sides, rules sort new requests automatically. Each request has a target for how soon the team should respond, and its history stays in one place.

## Problem I solved

A sorting rule that works once can still catch the wrong requests. To check mine, I sent one email that should match the rule and one that should not. Only the first was sorted, which is what I wanted.

## What I learned

I learned to test what should not happen, not only what should.

## What I would improve

I would write the list of test cases before building the rules.

---

[Week overview](README.md) | [Next: Connecting the help desks](2-connecting-the-help-desks.md)
