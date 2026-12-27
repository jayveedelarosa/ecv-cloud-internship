# Auto Scaling

I made the site add servers when it is busy and remove them when demand drops.

## Goal

I wanted the site to handle busy periods without paying for extra servers all the time.

## Diagram

![Diagram of a load balancer in a public subnet sending traffic to two servers in separate private subnets. Both servers are inside an Auto Scaling group.](images/architecture-4.png)

*The load balancer sends traffic to the Auto Scaling group. Two servers are shown, but the group can run one to five.*

## Tools used

- **EC2 Auto Scaling:** adds and removes virtual servers
- **AMI:** a saved image of a server, used to make copies
- **Launch templates:** saved settings for starting new servers
- **CloudWatch:** AWS monitoring
- **Application Load Balancer:** shares visitor traffic between servers

## What I built

I saved an image of the working server and created a launch template. I then set up an Auto Scaling group that runs one to five servers based on CPU use (how hard the servers are working).

To prove it worked, I ran a CPU stress test, which makes a server busy on purpose. New servers started and joined the load balancer while the site stayed online. When the load dropped, the extra servers were removed.

## Problem I solved

New servers must be ready without manual setup. If I had to set up each one by hand, scaling would not be automatic. The saved image solved this, because each new server starts as a copy of one that already works.

## What I learned

I learned that scaling down matters as much as scaling up. After testing, I set the group to zero servers to avoid costs.

## What I would improve

I would automate how the saved image is updated.

---

[Previous: Image upload](3-image-upload.md) | [Week overview](README.md) | [Next: Private access](5-private-access.md)
