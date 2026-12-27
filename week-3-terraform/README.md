# Week 3: Terraform

This was Week 3 of my cloud engineer internship at eCloudValley Philippines. In Week 1, I built a similar app setup by hand on AWS (Amazon's cloud platform). In Week 3, I built it with Terraform, a tool that creates cloud resources from code.

Each project builds on the one before it. I saved my progress with Git (a tool that tracks code changes) after each stage and used branches (separate lines of work) for the extra features.

The training provided starter code, guidance, and the sample Flask app. I extended the setup, deployed it, tested it, and fixed the problems described here.

## The finished system

![Diagram of end users reaching a load balancer in the public subnets over HTTP. It sends traffic to three app servers in a private subnet, which use product image storage and a products table. A NAT gateway handles outbound traffic. A laptop builds it all with Terraform.](images/architecture-5.png)

*The final setup, built from code with Terraform.*

## Projects

| Project | What I built | Problem I solved |
|---|---|---|
| [1. Web app with Terraform](1-web-app-with-terraform.md) | A working web app created from code | The firewall rules were not attached to the server |
| [2. Image upload](2-image-upload.md) | Photo uploads added through Terraform | A changed startup script did not affect the existing server |
| [3. Reusable modules](3-reusable-modules.md) | Separate code modules for the server, permissions, and database | Moving code could have deleted the database table |
| [4. Custom network](4-custom-network.md) | A network I control, with public and private sections | A public subnet setting pointed to a private one |
| [5. Private servers and load balancer](5-private-servers-and-load-balancer.md) | Three private servers behind one public entrance | The app server was open to the internet |

## Skills used

- **Infrastructure as code (creating cloud resources from code):** Terraform, reusable modules
- **Networking:** VPC, Application Load Balancer, NAT gateway
- **Servers:** EC2, Nginx
- **Storage and data:** S3, DynamoDB
- **Security:** IAM, security groups
- **App and version control:** Flask, Git

[Start with project 1: Web app with Terraform](1-web-app-with-terraform.md)
