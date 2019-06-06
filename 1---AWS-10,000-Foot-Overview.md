# Understand the difference between a region, an Availability Zone (AZ) and an Edge Location.

1. **A Region** is a physical location in the world which consists of two or more Availability Zones (AZ's)

2. **An AZ** is one or more discrete data centers, each with redundant power, networking and connectivity, housed in separate facilities

3. **Edge Locations** are endpoints for AWS which are used for cahching content. Typically this consists of 
   * Cloudfront
   * Amazon's Content Delivery Network (CDN)

4. Edge Locations > # of Availability Zones > # of Regions

5. A Virtual Private Cloud (VPC) is a virtual network dedicated to a single AWS account. It is logically isolated from other virtual networks in the AWS cloud, providing compute resources with security and robust networking functionality. 

6. RDS is a service for relational databases provided by AWS. DynamoDB is AWS' fast, flexible, no-sql database service. S3 provides the ability to store files in the cloud and is not suitable for databases, while EC2 is part of the compute family of services

7. VPC allows you to provision a logically isolated section of the AWS where you can launch AWS resources in a virtual network. Cloudfront is a fast, highly secure and programmable content delivery network (CDN). EC2 provides compute resources while RDS is Amazon's Relational Database System.