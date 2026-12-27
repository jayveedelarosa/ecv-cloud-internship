# Reusable Modules

I organized my Terraform code into modules (reusable groups of code) without losing any data.

## Goal

I wanted to organize my Terraform code (code that creates cloud resources) into parts that can be reused.

## Diagram

![Diagram of a laptop running the main Terraform project, which connects three modules. The server module creates an EC2 server, the permissions module creates an IAM role, and the database module creates a DynamoDB table.](images/architecture-3.png)

*The main project connects three modules, and each one creates its own part of the app.*

## Tools used

- **Terraform:** creates cloud resources from code
- **EC2:** virtual servers
- **IAM:** controls who and what can use AWS services
- **DynamoDB:** a managed AWS database
- **Git:** saves the history of code changes

## What I built

The training provided starter code for the server and permissions modules. I built the database module.

Each module has one job:

- **Server module:** creates the web server
- **Permissions module:** sets what the server is allowed to do
- **Database module:** creates the products table

The main project connects the three modules.

## Problem I solved

Moving the database code into a module carried a risk. Terraform could treat it as a new table and delete the old one, along with its data. I told Terraform that the table had only moved in the code.

Terraform's preview, which lists changes before they happen, showed that nothing would be destroyed. The existing products were still there afterward.

## What I learned

I learned to always read the preview before applying a change, especially when data is involved.

## What I would improve

I would add deletion protection (a setting that blocks accidental deletion) and backups for the table.

---

[Previous: Image upload](2-image-upload.md) | [Week overview](README.md) | [Next: Custom network](4-custom-network.md)
