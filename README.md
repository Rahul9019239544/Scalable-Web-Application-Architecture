# Scalable-Web-Application-Architecture

## Project Overview

This project demonstrates the deployment of a scalable and highly available web application architecture using Amazon Web Services (AWS). It uses EC2 instances, Elastic Load Balancing, Auto Scaling, Amazon RDS, and Amazon S3 to improve application availability, scalability, and storage management.

## Architecture

**Application Request Flow:**

```text
             Users
               |
               v
       Elastic Load Balancer
               |
               v
        Target Group
               |
               v
       EC2 Instances
       (Auto Scaling)
               |
               v
          Amazon RDS
         (Database)

        Amazon S3
      (Object Storage)
```

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Hosts the web application |
| Elastic Load Balancer | Distributes incoming traffic |
| Auto Scaling | Automatically adjusts EC2 capacity |
| Amazon RDS | Managed relational database |
| Amazon S3 | Scalable object storage |

## Key Features

- **Load Balancing:** Distributes incoming application traffic across EC2 instances.
- **Auto Scaling:** Automatically increases or decreases EC2 capacity based on demand.
- **High Availability:** Improves application availability through load distribution and instance management.
- **Database Management:** Uses Amazon RDS for managed database services.
- **Cloud Storage:** Uses Amazon S3 for scalable object storage.

## Implementation Steps

1. Created an AWS VPC and configured networking.
2. Launched and configured EC2 instances.
3. Created an Application Load Balancer and Target Group.
4. Configured a Launch Template and Auto Scaling Group.
5. Integrated Amazon RDS for database management.
6. Configured Amazon S3 for object storage.
7. Tested load balancing and automatic scaling functionality.

## Architecture Benefits

- Improved application availability.
- Automatic resource scaling based on traffic.
- Efficient traffic distribution.
- Managed database and storage services.
- Better scalability and infrastructure management.

## Skills Gained

- AWS Infrastructure Management
- EC2 and Load Balancing Configuration
- Auto Scaling Implementation
- VPC and Networking
- Amazon RDS and S3
- Cloud Architecture Design
- Infrastructure Troubleshooting

## Author

**Rahul Chyate**

Aspiring Cloud & DevOps Engineer

GitHub: [Rahul9019239544](https://github.com/Rahul9019239544)

---

*This project was developed as part of hands-on AWS Cloud Engineer training and practical learning.*
