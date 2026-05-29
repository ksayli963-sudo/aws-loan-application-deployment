# Scalable Loan Application Deployment on AWS 

## Project Overview

This project demonstrates the deployment of a scalable finance-based loan application on AWS using core cloud infrastructure services. The application was hosted on Amazon EC2 with a MySQL database deployed on Amazon RDS, ensuring secure, reliable, and efficient application performance.

The infrastructure was designed following cloud best practices for networking, access management, and database security.

---

# AWS Services Used

| Service            | Purpose                                  |
| ------------------ | ---------------------------------------- |
| Amazon EC2         | Hosting the loan application             |
| Amazon RDS (MySQL) | Managed relational database              |
| Amazon VPC         | Secure network isolation                 |
| IAM                | Access control and permission management |
| Security Groups    | Firewall configuration                   |
| Route Tables       | Network traffic routing                  |

---

# Key Features

 Scalable cloud infrastructure
 Secure VPC network configuration
 MySQL database hosted on Amazon RDS
 IAM-based controlled access management
 Secure communication using Security Groups
 Reliable application hosting on EC2

---

# Architecture Overview

```text
            Users
              │
              ▼
        Amazon EC2 Instance
       (Loan Application)
              │
              ▼
       Amazon RDS MySQL
          (Database)
```

---

# Implementation Steps

## 1. VPC Configuration

* Created custom VPC
* Configured public and private subnets
* Configured route tables and internet connectivity

---

## 2. EC2 Deployment

* Launched Amazon EC2 instance
* Hosted loan application
* Configured inbound and outbound traffic rules

---

## 3. Database Setup

* Created MySQL database using Amazon RDS
* Connected application with RDS database
* Configured secure database access

---

## 4. IAM Configuration

* Created IAM roles and policies
* Assigned controlled permissions
* Ensured secure AWS resource access

---

# Security Best Practices

* Implemented VPC isolation
* Restricted database access using Security Groups
* Used IAM roles instead of hardcoded credentials
* Controlled network traffic using subnet configuration

---

# Learning Outcomes

Through this project, I learned:

* AWS cloud infrastructure deployment
* EC2 and RDS integration
* VPC networking fundamentals
* IAM permission management
* Secure cloud architecture design

---

# Future Improvements

* Add Auto Scaling Group for scalability
* Configure Load Balancer
* Implement CI/CD pipeline
* Add CloudWatch monitoring and alerts
* Containerize application using Docker

---

# Conclusion

This project provided hands-on experience in deploying a real-world cloud-based application using AWS services. It helped strengthen understanding of cloud networking, database integration, infrastructure security, and scalable application deployment.

---

# Author

**Sayali Sanjay Kambale**
AWS & Cloud Enthusiast 
