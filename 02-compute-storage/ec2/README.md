![ec2-basic](/02-compute-storage/ec2/images/ec2-basic.jpeg)

# AWS EC2 and Instance Types — Beginner-Friendly Explanation

Let's imagine you have a Laravel + Vue application, and you want to deploy it online.

You need a computer that:

- Runs your Laravel application.
- Runs Nginx and PHP.
- Connects to MySQL.
- Handles requests from users.
- Stays online 24/7.

You could buy a physical server and keep it in your office.

But there's another option: **rent a computer from AWS**.

> That rented computer is called an **EC2 instance**.

---

## 1. What is EC2?

EC2 stands for **Elastic Compute Cloud**.

In simple words:

> **EC2 = A virtual computer that you rent from AWS.**

For example, suppose you want to deploy your Laravel application.

You go to AWS and create an EC2 instance with:

- Ubuntu Linux
- 2 CPU cores
- 4 GB RAM
- 30 GB storage

AWS creates a virtual computer for you.

You receive a public IP address, for example:

```text
13.201.45.100
```

Now you can connect to it using SSH:

```bash
ssh -i my-key.pem ubuntu@13.201.45.100
```

**What happens behind the scenes?**

1. AWS has powerful physical servers inside its data centers.
2. Those physical servers have CPUs, RAM, disks, and network connections.
3. AWS uses virtualization technology to divide physical server resources into separate virtual machines.
4. AWS creates a virtual machine for your EC2 instance.
5. Ubuntu runs inside that virtual machine.
6. You connect to it remotely using SSH.

> **Important:** You don't need to purchase or maintain the physical server. AWS manages the underlying infrastructure.

---

## 2. What happens when you create an EC2 instance?

Suppose you're deploying your application.

You open:

```text
AWS Console → EC2 → Instances → Launch instances
```

![ec2-instance](/02-compute-storage/ec2/images/ec2-instance.jpeg)

You'll see several options.

Let's understand the important ones.

### Step 1: Choose an operating system (AMI)

![choose-operating-system](/02-compute-storage/ec2/images/choose-operating-system.jpeg)

AWS asks: **Which operating system do you want?**

For example:

- Ubuntu
- Amazon Linux
- Windows Server
- Red Hat Linux

Suppose you select Ubuntu 24.04.

**Behind the scenes:**

AWS takes an existing machine image containing Ubuntu and uses it to initialize your new virtual machine.

> Think of an **AMI** as a prepared operating-system template.

### Step 2: Choose an instance type

![choose-instance-type](/02-compute-storage/ec2/images/step-2-instance-type.jpeg)

AWS asks: **How powerful should your virtual computer be?**

For example:

- 2 CPU cores
- 4 GB RAM
- 100 GB RAM

Actually, AWS offers predefined combinations of CPU, RAM, networking, and other resources.

These combinations are called **instance types**.

We'll explore them in detail below.

### Step 3: Configure storage

Suppose you select 30 GB.

**Behind the scenes:**

AWS creates an **EBS volume** (virtual disk) and attaches it to your EC2 instance.

Your Ubuntu operating system, application files, and other stored data can live on this disk.

> Think of it as the hard drive of your rented computer.

### Step 4: Configure a key pair

AWS asks you to create or select a key pair.

You download a `.pem` file.

Example:

```text
quickrx-server.pem
```

**Behind the scenes:**

- AWS stores the public key.
- You keep the private key (`.pem`).
- When you connect through SSH, your computer proves that it possesses the matching private key.
- AWS allows the connection if authentication succeeds and network access is permitted.

> Most professional developers and DevOps engineers use **SSH key-based authentication**, not password-based SSH login, for AWS EC2 production servers.

**Example: Configure SSH aliases**

On your Mac, edit:

```bash
nano ~/.ssh/config
```

Add:

```text
Host staging
    HostName 10.0.1.10
    User ubuntu
    IdentityFile ~/.ssh/staging.pem

Host production
    HostName 10.0.1.20
    User ubuntu
    IdentityFile ~/.ssh/production.pem
```

Now you can simply type:

```bash
ssh staging
```

Or:

```bash
ssh production
```

This is a very common developer workflow.

### Step 5: Launch

You click **Launch instance**.

AWS creates the virtual machine and starts Ubuntu.

After a short time, your instance becomes available.

You can SSH into it and install:

```bash
sudo apt update
sudo apt install nginx
sudo apt install php8.4
```

**Congratulations! You now have a virtual Linux server.**

---

## Understand instance families

AWS groups instance types into families based on what they're designed to do.

Here are the important families:

### 1. General Purpose — T and M

Balanced CPU and RAM.

Examples: `t3`, `t4g`, `m7i`.

**Practical use:**

- Laravel applications
- Vue applications
- Small APIs
- Development servers

### 2. Compute Optimized — C

More CPU power relative to RAM.

Examples: `c7i`, `c7g`.

**Practical use:**

- Heavy background jobs
- Image processing
- Video encoding
- CPU-intensive calculations

### 3. Memory Optimized — R, X

More RAM relative to CPU.

Examples: `r7i`, `x8i`.

**Practical use:**

- Large databases
- Redis
- In-memory applications
- Applications processing large datasets

### 4. Accelerated Computing — G, P

Includes powerful GPUs or other accelerators.

**Practical use:**

- AI model training
- Machine learning
- 3D rendering
- GPU-intensive workloads

### 5. Storage Optimized — I, D

Designed for workloads requiring high-speed local storage and disk operations.

**Practical use:**

- Large-scale data processing
- Search engines
- Data-intensive applications

> You don't need to memorize all these families. Just understand that AWS offers different computers for different workloads.

---

## What happens if your application becomes bigger?

Imagine you initially create:

```text
t3.medium → 4 GB RAM
```

After six months:

- More users visit your website.
- More Laravel requests arrive.
- More queue workers run.
- PHP-FPM needs more memory.
- RAM usage reaches 95%.

Your application becomes slow or starts experiencing out-of-memory errors.

**What can you do?**

You can stop the EC2 instance, change its instance type to `t3.large`, and start it again (subject to instance compatibility and configuration).

![change-instance-type](/02-compute-storage/ec2/images/change-instance-type.jpeg)

Now you have:

- **Previously:** 4 GB RAM.
- **Now:** 8 GB RAM.

You don't need to manually purchase RAM or replace physical hardware.

AWS handles the underlying infrastructure change.

> **One important thing:** stopping an instance causes downtime, and its public IPv4 address can change unless you use an **Elastic IP**.

---

## 5. What is a burstable instance? (Important for T2, T3, T4g)

You might wonder why AWS has T-series instances.

Let's use an example.

Suppose your Laravel application usually receives 100 requests per minute.

But suddenly, 5,000 users visit your website because of a marketing campaign.

Your server suddenly needs more CPU power.

T3 and T4g instances use something called **CPU credits**.

> Think of CPU credits like a battery.

- When CPU usage is low, the instance earns CPU credits.
- When CPU usage suddenly increases, it can spend those credits to use more CPU.
- When credits run out, CPU performance may be limited to its baseline level, depending on the instance's credit configuration.

This is useful for applications where CPU usage is usually low but occasionally increases.

For continuously heavy CPU workloads, C-series instances may be a better choice.

---

## 6. How do you choose an instance type in AWS?

Let's make it simple.

**Quick decision guide**

| Your requirement | Consider |
|---|---|
| Small Laravel website | T3 / T4g |
| General production application | M series |
| Heavy CPU processing | C series |
| Large database / high RAM | R series |
| AI / GPU processing | G / P series |
| Heavy disk operations | I / D series |
