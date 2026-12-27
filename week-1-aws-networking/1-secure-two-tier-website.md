# Secure Two-Tier Website

I put a website online while keeping its servers hidden from the internet.

## Goal

Visitors should be able to open the website, but nobody on the internet should be able to reach its servers directly.

## Diagram

![Diagram of a private network. End users reach a load balancer over HTTPS, and it sends traffic to two private web servers. An admin connects through a jumpbox. The servers reach the internet only through a NAT gateway.](images/architecture-1c-complete-website.png)

*The complete website: visitors enter through the load balancer, and admin work goes through the jumpbox.*

## Tools used

- **VPC:** a private network inside AWS
- **EC2:** virtual servers
- **Application Load Balancer:** shares visitor traffic between servers
- **Route 53:** connects the domain name to the site
- **Certificate Manager:** provides the certificate for HTTPS
- **Nginx:** web server software
- **Linux:** the servers' operating system

## What I built

I built a network across two zones (separate AWS locations), with public and private subnets (sections of the network). An internet gateway connects the public side to the internet. A NAT gateway lets private servers reach out without letting the internet reach in. Route tables and network rules control where traffic can go.

Two private web servers running Nginx sit behind the load balancer. A jumpbox (a guarded server used only for admin access) is the only way in for admin work. The site uses a custom domain with HTTPS, which encrypts traffic.

![Diagram of an earlier stage. A server in a public subnet connects to a server in a private subnet, which reaches the internet through a NAT gateway.](images/architecture-1b-servers.png)

*An earlier stage, with one public server and one private server.*

## Problem I solved

The private web server did not answer requests. Its security group (a firewall around the server) had no rule for web traffic. I added the rule and it worked.

## What I learned

I learned to keep one guarded entrance instead of exposing every server.

## What I would improve

- Accept web traffic only from the load balancer.
- Use Session Manager (an AWS tool for connecting to servers) instead of a jumpbox.

---

[Week overview](README.md) | [Next: Real application](2-real-application.md)
