📌 Project Overview

This project demonstrates how to deploy a dynamic PHP web application on an Amazon EC2 instance and connect it to an Amazon Aurora MySQL database.

The web application runs on Apache and PHP on EC2, while application data is stored in an Aurora MySQL database.

The EC2 instance and Aurora database are placed within the same VPC, with Security Groups controlling communication between the web server and database.

🏗️ Architecture

Internet
↓
HTTP :80
↓
EC2
Apache + PHP
Web Application
↓
MySQL :3306
↓
Aurora MySQL
Database: webapp
Tables: users, students

Same VPC

SG-Web → SG-Aurora :3306

☁️ AWS Services & Technologies Used
Amazon EC2
Amazon Aurora MySQL
Amazon VPC
Security Groups
Apache
PHP
MySQL/MariaDB Client

🔧 Project Implementation
1. Launched an EC2 Instance

An EC2 instance was launched to host the PHP web application.

2. Created an EC2 Security Group

A security group was configured to allow HTTP traffic on port 80 and SSH access for administration.

3. Connected to EC2 Using SSH

The EC2 instance was accessed securely through SSH.

4. Installed Apache

Apache was installed and configured as the web server.

5. Tested Apache

The Apache server was tested by accessing the EC2 public IP address and verifying that the web server was working.

6. Installed PHP

PHP and the required packages for connecting PHP with MySQL were installed on EC2.

7. Created a PHP Test Page

A PHP test page was created to verify that PHP was working correctly with Apache.

8. Created Aurora MySQL

An Amazon Aurora MySQL database was created to store the application's data.

9. Created MySQL Security Group

A database security group was configured to allow MySQL traffic on port 3306 from the EC2 security group.

This allows EC2 to communicate with Aurora without exposing the database directly to the internet.

10. Retrieved the Aurora Endpoint

The Aurora endpoint was obtained for establishing the database connection from EC2.

11. Installed MySQL Client and Connected EC2 to Aurora

The MySQL client was installed on EC2 and used to establish a connection with the Aurora MySQL database.

The connection was made using the Aurora endpoint and MySQL port 3306.

12. Created Database and Tables

A database named webapp was created.

The database contains the following tables:

users
students

The students table was used to store student information such as ID, name, email, and course.

13. Tested Database Insertion

Data was inserted into the database and verified to confirm that the web application and Aurora database were communicating successfully.

🔐 Security Configuration

The project uses separate Security Groups for the web server and database.

EC2 Security Group:

SSH — Port 22
HTTP — Port 80

Aurora Security Group:

MySQL/Aurora — Port 3306
Source — EC2 Security Group

This configuration allows database access only from the EC2 web server.

🧪 Testing

The application was tested by:

Accessing the web application through the EC2 public IP
Verifying that Apache was running
Verifying that PHP was working
Connecting EC2 to Aurora MySQL
Accessing the webapp database
Checking the users and students tables
Inserting data into the database
Displaying database records through the web application


📸 Screenshots
1. EC2 Setup
Launched EC2 Instance

Created EC2 Security Group

Connected to EC2 Using SSH

2. Web Server Configuration
Installed Apache

Tested Apache

Installed PHP

Created PHP Test Page

3. Aurora MySQL Setup
Created Aurora MySQL

Created MySQL Security Group

Aurora Endpoint

4. EC2–Aurora Connectivity
Installed MySQL Client and Connected EC2 to Aurora

5. Database Configuration and Testing
Created Database and Table

Tested Database Insertion
🔑 Key Learnings
Learned how to deploy a PHP web application on Amazon EC2.
Configured Apache as a web server.
Installed and configured PHP.
Connected a PHP application to Amazon Aurora MySQL.
Learned EC2-to-Aurora networking.
Configured Security Groups for controlled database access.
Created and managed MySQL databases and tables.
Performed database insertion and retrieval.
Troubleshot PHP, MySQL, and connectivity issues.
Understood the architecture of a basic AWS web application.
📊 Project Flow


Internet → EC2 → Apache + PHP → Aurora MySQL

EC2 Security Group → Aurora Security Group → MySQL :3306

Database: webapp

Tables: users, students

✅ Project Status

Completed

The PHP web application was successfully deployed on Amazon EC2 and connected to Amazon Aurora MySQL.
