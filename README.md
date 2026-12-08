# AWS-secure-three-tier-web-application
AWS Secure Three-Tier Web Application Deployment Using VPC, Nginx, Tomcat &amp; RDS

# AWS Secure Three-Tier Web Application Deployment

## Project Overview

This project demonstrates the deployment of a student registration web application using a secure three-tier architecture on Amazon Web Services (AWS).

The infrastructure is built inside a single Amazon VPC with three subnets:

1. **Public subnet** – Hosts an Nginx reverse proxy server.
2. **Private application subnet** – Hosts the Java application running on Apache Tomcat.
3. **Private database subnet** – Contains an Amazon RDS for MariaDB database.

The application code is downloaded from an Amazon S3 bucket and deployed on the private application server. Incoming web requests reach the Nginx proxy server first, which forwards them to the Tomcat application server.

## Architecture

<img width="1314" height="662" alt="image" src="https://github.com/user-attachments/assets/3269ba5c-af71-451e-bdb1-b0b0370c4e2b" />


## AWS Services and Technologies

| Service / Technology | Purpose |
|---|---|
| Amazon VPC | Isolated network environment |
| Public Subnet | Hosts the Nginx proxy server |
| Private Subnets | Host the application and database tiers |
| Internet Gateway | Provides internet connectivity to the public subnet |
| NAT Gateway | Allows outbound internet access from private resources |
| Route Tables | Control network traffic routing |
| Amazon EC2 | Hosts Nginx and Tomcat |
| Nginx | Reverse proxy for incoming HTTP requests |
| Java | Application runtime |
| Apache Tomcat | Runs the Java web application |
| Amazon S3 | Stores the application code |
| Amazon RDS for MariaDB | Managed relational database |
| Security Groups | Control traffic between infrastructure components |
| SSH | Remote server administration |

## Network Architecture

The project uses one VPC with the CIDR block:

`10.0.0.0/16`

The VPC contains three subnets:

| Subnet | Type | Component |
|---|---|---|
| Proxy Subnet | Public | Nginx EC2 |
| Application Subnet | Private | Tomcat EC2 |
| Database Subnet | Private | Amazon RDS |

### Network Configuration

- An Internet Gateway is attached to the VPC.
- The public route table is associated with the public subnet.
- The private route table is associated with the private subnets.
- A NAT Gateway is deployed in the public subnet.
- Private resources use the NAT Gateway for outbound internet access where required.

## Application Flow

1. A user opens the web application using the public IP or DNS address of the Nginx proxy server.
2. The request reaches the Nginx server through HTTP port 80.
3. Nginx acts as a reverse proxy and forwards the request to the Tomcat server in the private application subnet.
4. Tomcat processes the Java application.
5. The application connects to Amazon RDS for MariaDB to store or retrieve student registration data.
6. The application response is returned through Tomcat and Nginx to the user's browser.

## Implementation Steps

### 1. Create the VPC

- Create a custom VPC.
- Configure the CIDR block as `10.0.0.0/16`.

### 2. Create Three Subnets

- Create one public subnet for the proxy server.
- Create one private subnet for the application server.
- Create one private subnet for the database tier.
- Enable auto-assign public IPv4 for the public subnet.

### 3. Configure Internet Gateway and Route Tables

- Create and attach an Internet Gateway to the VPC.
- Configure the public route table with a default route to the Internet Gateway.
- Create a private route table and associate it with the private subnets.
- Create a NAT Gateway in the public subnet.
- Add the NAT Gateway as the default route for private subnet outbound internet access.

### 4. Configure Security Groups

Create security groups for the infrastructure components.

Example traffic requirements:

| Component | Port | Purpose |
|---|---:|---|
| Nginx Proxy | 80 | HTTP access |
| EC2 Servers | 22 | SSH administration |
| Tomcat | 8080 | Application traffic |
| RDS MariaDB | 3306 | Database connection |

Restrict application and database access to the required source security groups. SSH should be restricted to trusted administrative IP addresses.

### 5. Launch EC2 Instances

Launch the following EC2 instances:

- Proxy server in the public subnet.
- Application server in the private application subnet.

Configure the required security groups and SSH access. Use the proxy server as the jump host to access the private application server.

### 6. Configure Nginx on the Proxy Server

- Connect to the proxy EC2 instance using SSH.
- Update the system packages.
- Install Nginx.
- Start and enable the Nginx service.
- Edit the Nginx configuration file.
- Configure a reverse proxy to forward application requests to the private Tomcat server.

Example configuration concept:

```nginx
server {
    listen 80;

    location / {
        proxy_pass http://PRIVATE_APP_IP:8080/student;
    }
}
```

Replace `PRIVATE_APP_IP` with the actual private IP address of your application server. Keep actual infrastructure details out of public documentation.

Restart Nginx after validating the configuration.

### 7. Configure the Java Application Server

- Connect to the private application EC2 instance through the proxy server.
- Install Java.
- Download the Apache Tomcat archive.
- Extract and configure Tomcat.
- Download the student application code from the S3 bucket.
- Place the application under Tomcat's `webapps` directory.
- Start Tomcat using its startup script.

### 8. Create the Amazon RDS Database

- Open Amazon RDS.
- Create a MariaDB database.
- Select the project VPC and appropriate database subnet configuration.
- Configure the database credentials.
- Attach the database security group.
- Allow database traffic from the application server's security group.
- Save the database endpoint securely.

### 9. Connect the Application to RDS

- Access the application server configuration.
- Configure the database connection details.
- Update the database username, password, and endpoint.
- Ensure the application uses the correct database connection settings.
- Restart the application if required.

### 10. Test the Application

- Open the Nginx proxy's public IP or DNS address in a browser.
- Test the student registration application.
- Submit registration details.
- Verify that the application communicates with the database.

## Key Concepts Demonstrated

- AWS VPC and subnet design
- Public and private network architecture
- Internet Gateway and NAT Gateway
- Route table configuration
- Security group configuration
- EC2 instance deployment
- SSH and jump-host access
- Nginx reverse proxy
- Java application deployment using Apache Tomcat
- Application code retrieval from Amazon S3
- Amazon RDS for MariaDB
- Three-tier application communication

## Project Screenshots

<img width="1917" height="1078" alt="Screenshot 2026-12-08 001417" src="https://github.com/user-attachments/assets/34c7442e-85f3-46f4-8380-b94e751165b1" />
Main screenshot

<img width="1917" height="1078" alt="Screenshot 2026-12-08 001424" src="https://github.com/user-attachments/assets/1a00252e-916d-437a-bdfb-acafa99ba810" />
Data stored screenshot




---

## Summary

Successfully deployed a Java-based student registration application using a three-tier architecture on AWS. Configured Nginx as a reverse proxy, deployed the application on Apache Tomcat in a private subnet, and connected it to Amazon RDS for MariaDB.

This project provided hands-on experience with AWS networking, EC2, VPC, application deployment, reverse proxy configuration, and database connectivity.

**Author:** Arya Dalvi
