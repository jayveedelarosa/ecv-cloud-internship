# Custom Network

I moved the app from the default AWS network to one I control.

## Goal

The app was running in the default network that AWS provides. I wanted to run it in a network I control.

## Diagram

![Diagram of a custom network with three public and three private subnets. End users reach an app server in the public section over HTTP. The server uses storage for product images and a products table. The private section is empty. A laptop builds the network with Terraform.](images/architecture-4.png)

*The app server runs in a public subnet, and the private subnets are empty at this stage.*

## Tools used

- **Terraform:** creates cloud resources from code
- **VPC:** a private network inside AWS
- **EC2:** virtual servers
- **Git:** saves the history of code changes

## What I built

The training provided the starter code for the network module. I configured it, corrected it, and moved the server into it.

The module (a reusable group of Terraform code) creates a VPC with three public and three private subnets (sections of the network). It also creates an internet gateway, which connects the public side to the internet, and the routing that directs traffic.

I moved the server to a public subnet in the new network. The private subnets were ready for the next project.

## Problem I solved

The setting meant for the public subnet pointed to a private one. I corrected it so the server was placed in the public subnet and could be reached.

The app still worked after the move, and AWS showed the server in the public subnet.

## What I learned

I learned that a name in code can be wrong, so I should check what it really points to.

## What I would improve

I would move the server to a private subnet. The next project does this.

---

[Previous: Reusable modules](3-reusable-modules.md) | [Week overview](README.md) | [Next: Private servers and load balancer](5-private-servers-and-load-balancer.md)
