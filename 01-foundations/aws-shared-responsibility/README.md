# AWS Shared Responsibility Model

Let's understand this through a real example: You deploy your Laravel application on an AWS EC2 server.

Imagine you rent a computer from AWS. You install Ubuntu, PHP, MySQL, Nginx, and deploy your Laravel application.

**Now, who is responsible for keeping everything secure?**

That's where the AWS Shared Responsibility Model comes in.

---

## First, understand what AWS actually does

Suppose you create an EC2 instance.

![shared-responsibility](/01-foundations/aws-shared-responsibility/images/shared-responsibility.jpeg)

**Behind the scenes:**

1. AWS has a physical data center.
2. Inside that data center, AWS has physical servers.
3. AWS uses virtualization technology to divide physical server resources.
4. AWS gives your EC2 instance a portion of those resources.
5. You access your virtual server remotely through SSH.

> You don't physically manage the computer. AWS does that.

---

**But here's the important question:**

> Who manages Ubuntu, PHP, MySQL, and your Laravel application?

## You do!
