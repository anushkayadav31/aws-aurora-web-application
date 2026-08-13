📌 Project Overview

This project demonstrates how to deploy a dynamic PHP web application on an Amazon EC2 instance and connect it to an Amazon Aurora MySQL database.

The web application runs on Apache + PHP on EC2, while application data is stored and managed in an Aurora MySQL database within the same VPC.

The project also demonstrates how Security Groups control communication between the EC2 web server and Aurora database.

🏗️ Architecture
                         INTERNET
                             │
                         HTTP :80
                             │
                             ▼
                  ┌──────────────────┐
                  │       EC2        │
                  │                  │
                  │  Apache + PHP    │
                  │ Web Application  │
                  └────────┬─────────┘
                           │
                       MySQL :3306
                           │
                           ▼
                  ┌──────────────────┐
                  │   Aurora MySQL   │
                  │                  │
                  │ Database: webapp │
                  │                  │
                  │ ┌──────────────┐ │
                  │ │    users     │ │
                  │ │   students   │ │
                  │ └──────────────┘ │
                  └──────────────────┘

                         SAME VPC

                 SG-Web → SG-Aurora :3306
☁️ AWS Services & Technologies Used
Amazon EC2 — Hosts the web application
Amazon Aurora MySQL — Stores application data
Amazon VPC — Provides network isolation
Security Groups — Controls inbound and outbound traffic
Apache — Web server
PHP — Server-side programming
MySQL/MariaDB Client — Database connectivity
🔧 Project Implementation
1. Launch EC2 Instance

An EC2 instance was launched to host the web application.

The instance was configured with the required network and security settings.

2. Install Apache

Apache was installed and configured as the web server.

sudo dnf install httpd -y

Apache was then started and enabled:

sudo systemctl start httpd
sudo systemctl enable httpd
3. Install PHP and MySQL Support

PHP and the required MySQL connectivity package were installed.

PHP was used to create the dynamic web application and communicate with Aurora MySQL.

4. Configure EC2 Security Group

The EC2 security group was configured to allow HTTP traffic:

HTTP
Port: 80
Source: 0.0.0.0/0

This allows users to access the web application through the EC2 public IP.

5. Create Aurora MySQL Database

An Aurora MySQL database was created in the same VPC.

Database:

webapp

Tables:

users
students
6. Configure Aurora Security Group

The Aurora security group was configured to allow MySQL traffic from the EC2 security group.

Type: MySQL/Aurora
Port: 3306
Source: SG-Web

This allows the EC2 instance to communicate with Aurora without opening the database directly to the internet.

7. Connect EC2 to Aurora

The Aurora database was accessed from the EC2 instance using the Aurora endpoint:

mysql -h YOUR-AURORA-ENDPOINT -u admin -p

The webapp database was then selected:

USE webapp;
8. Create Database Tables

The application database contains:

webapp
├── users
└── students

The students table stores student information such as:

id
name
email
course
9. Create PHP Web Application

A PHP application was created under the Apache web directory:

/var/www/html/index.php

The PHP application connects to Aurora using MySQLi.

The application can retrieve and display data stored in the Aurora database.

10. Test the Web Application

The application was accessed through the EC2 public IP:

http://EC2-PUBLIC-IP/

The application was tested by:

Loading the webpage
Connecting to the Aurora database
Retrieving student data
Displaying database records
Verifying that the EC2-to-Aurora connection works successfully
🧪 Troubleshooting

During implementation, several issues were encountered and resolved, including:

Apache web server configuration
EC2 connectivity
Aurora security-group configuration
Database/table availability
PHP HTTP 500 errors
SQL query errors
Missing database columns
PHP-to-Aurora connectivity

These troubleshooting steps helped verify each layer of the application architecture.

📸 Screenshots
Architecture Diagram

EC2 Instance

Security Groups

Aurora Database

Database Tables

Working Web Application

Application Testing

🔑 Key Learnings
Learned how to deploy a web application on Amazon EC2
Configured Apache as a web server
Used PHP for server-side application development
Connected PHP to Amazon Aurora MySQL
Learned EC2-to-Aurora networking
Configured Security Groups for controlled database access
Created and managed MySQL databases and tables
Tested database connectivity from EC2
Troubleshot PHP and SQL errors
Understood the architecture of a basic AWS web application

📊 Project Architecture Flow
User
 │
 │ HTTP :80
 ▼
EC2
 │
 │ Apache + PHP
 │
 │ MySQL :3306
 ▼
Aurora MySQL
 │
 ▼
webapp
 ├── users
 └── students
✅ Project Status

Completed

The PHP web application was successfully deployed on Amazon EC2 and connected to an Amazon Aurora MySQL database.
