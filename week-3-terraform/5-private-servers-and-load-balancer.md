# Private Servers and Load Balancer

I hid the app servers from the internet and shared visitor traffic between three of them.

## Goal

I wanted several servers to share the traffic, with none of them open to the internet.

## Diagram

![Diagram of end users reaching a load balancer in the public subnets over HTTP. It sends traffic to three app servers in a private subnet, which use product image storage and a products table. A NAT gateway handles outbound traffic. A laptop builds it all with Terraform.](images/architecture-5.png)

*Visitors enter through the load balancer, which shares traffic between three private servers.*

## Tools used

- **Terraform:** creates cloud resources from code
- **VPC:** a private network inside AWS
- **EC2:** virtual servers
- **Application Load Balancer:** shares visitor traffic between servers
- **NAT gateway:** lets private servers reach out to the internet
- **S3:** AWS file storage
- **DynamoDB:** a managed AWS database
- **Git:** saves the history of code changes

## What I built

The training set the goal. I extended the Terraform code to reach it.

I moved the server to a private subnet (a section of the network) with no public address. The load balancer became the only public entrance. The NAT gateway lets private servers reach out for setup.

I then changed one server into three identical servers. All three passed the load balancer's health checks (regular tests that a server is working). I could still add and view products.

## Problem I solved

The app server was directly open to the internet. After the change, it accepted web traffic only from the load balancer.

Changing one server into three also broke older code that expected only one. I found that code and removed it.

## What I learned

I learned that with modules (reusable groups of code) in place, going from one server to three was a small code change.

## What I would improve

- Spread the servers across more than one zone (separate AWS locations).
- Add HTTPS (encrypted traffic).
- Add auto scaling (matching the number of servers to demand).

---

[Previous: Custom network](4-custom-network.md) | [Week overview](README.md)
