# AWS Global Infrastructure

![aws-infrustucture](/01-foundations/aws-global-infrastructure/images/aws-infrustucture.jpeg)

AWS has infrastructure around the world, organized into three important concepts:

1. Regions
2. Availability Zones (AZs)
3. Edge Locations

---

## 1. Region — A geographical location

![geographical-location](/01-foundations/aws-global-infrastructure/images/geographical-location.jpeg)

> A Region is a geographical area where AWS has built its data centers.

For example, AWS has Regions in:

- Mumbai, India
- Singapore
- Tokyo, Japan
- London, UK
- Frankfurt, Germany
- Northern Virginia, USA

---

## 2. Availability Zone (AZ) — Separate data center locations inside a Region

Suppose you selected the Singapore Region.

Inside Singapore, AWS has multiple Availability Zones.

![availability-zone](/01-foundations/aws-global-infrastructure/images/availability-zone.jpeg)

> An Availability Zone is one or more isolated data centers within an AWS Region.

For example, imagine the Singapore Region has three Availability Zones:

- ap-southeast-1a
- ap-southeast-1b
- ap-southeast-1c

Each AZ has independent infrastructure.

Now imagine the data center in AZ A experiences a serious power or network failure.

Your website becomes unavailable.

**That's a problem!**

AWS solves this problem by providing multiple Availability Zones.

---

## 3. Edge Locations — Deliver content faster to users

Now imagine your MyShop website is hosted in Singapore.

A customer from Bangladesh visits your website.

Your website contains:

- Product images
- CSS files
- JavaScript files
- Videos

Every time someone requests these files, data needs to travel across the network.

What if you have customers in Italy or the USA?

Sending everything from Singapore to those customers can cause unnecessary delays.

AWS has another solution: Edge Locations.

What if you have customers in Italy or the USA?

Sending everything from Singapore to those customers can cause unnecessary delays.

AWS has another solution: Edge Locations.

![edge-location](/01-foundations/aws-global-infrastructure/images/edge-location.jpeg)

> An Edge Location is a location where AWS can cache and deliver content closer to users.

Let's understand with an example.

Your MyShop website is hosted in Singapore.

A customer in Bangladesh requests a product image.

Initially, the image might be fetched from your Singapore server.

But AWS CloudFront can cache that image at an edge location closer to the customer.

The next customer requesting the same image can receive it from that nearby cache.
