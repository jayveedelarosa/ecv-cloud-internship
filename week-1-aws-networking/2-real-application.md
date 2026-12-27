# Real Application

I replaced the static page with a real product app that saves its data.

## Goal

The first website only showed a fixed page. I wanted to run a real app that stores information.

## Diagram

![Diagram of end users reaching a load balancer over HTTPS. It sends requests to a private app server, where Nginx passes them to a Flask app. The app stores data in a DynamoDB table, and the server has an IAM role.](images/architecture-2.png)

*A request travels from the visitor to the private app server, and the data is saved in DynamoDB.*

## Tools used

- **EC2:** virtual servers
- **DynamoDB:** a managed AWS database
- **IAM:** controls who and what can use AWS services
- **Application Load Balancer:** sends visitor traffic to healthy servers
- **Nginx:** web server software
- **Flask:** a Python tool for building web apps
- **Gunicorn:** runs the Python app
- **systemd:** the Linux service manager

## What I built

The sample Flask app was provided for the training. I deployed and configured it. I did not write it.

I ran the app on a private Ubuntu (Linux) server. Nginx receives each request and passes it to the app. DynamoDB stores the products. Gunicorn and systemd keep the app running after a disconnect or restart.

## Problem I solved

The app could not save data because the server had no permission to use the database. I attached an IAM role (a set of permissions the server can use). This meant no access keys were stored on the server.

I also fixed two smaller problems:

- An older Flask version did not work with the newer Python version, so I used compatible versions.
- The load balancer marked the server unhealthy because it checked a page that did not exist. I pointed it to a working page.

## What I learned

I learned to give a server permission through a role instead of storing access keys on it.

## What I would improve

I would replace full database access with only the permissions the app needs.

---

[Previous: Secure two-tier website](1-secure-two-tier-website.md) | [Week overview](README.md) | [Next: Image upload](3-image-upload.md)
