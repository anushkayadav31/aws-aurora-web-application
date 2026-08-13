# 🔗 Connect a Web Application with Amazon Aurora MySQL

## 📌 Project Overview

This project demonstrates how to deploy a dynamic PHP web application on an Amazon EC2 instance and connect it to an Amazon Aurora MySQL database.

The web application was hosted using Apache and PHP on EC2, while application data was stored in an Aurora MySQL database.

The EC2 instance and Aurora database were configured within the same VPC, with Security Groups controlling communication between the web server and database.

The project demonstrated how a web application can securely communicate with a managed relational database in AWS.

---

## 🎯 Objective

The objective of this practical was to understand and implement:

- Amazon EC2
- Amazon Aurora MySQL
- Amazon VPC
- Security Groups
- Apache Web Server
- PHP
- MySQL Client
- EC2-to-Aurora connectivity
- Database and table creation
- PHP-to-MySQL connectivity
- Database insertion and retrieval
- Basic AWS web application architecture

---

## ☁️ AWS Services & Technologies Used

- Amazon EC2
- Amazon Aurora MySQL
- Amazon VPC
- Security Groups
- Apache
- PHP
- MySQL/MariaDB Client

---

## 🏗️ Architecture

![AWS Architecture](architecture/architecture-diagram.png)

### Architecture Flow

Internet  
↓  
HTTP :80  
↓  
EC2 Instance  
↓  
Apache + PHP  
↓  
MySQL :3306  
↓  
Aurora MySQL  
↓  
`webapp` Database  
↓  
`users` + `students` Tables

**Network:** Same VPC

**Security:** SG-Web → SG-Aurora :3306

---

## 🔐 Security Configuration

### EC2 Security Group

The EC2 Security Group was configured to allow:

- SSH — Port 22
- HTTP — Port 80

### Aurora Security Group

The Aurora Security Group was configured to allow:

- MySQL/Aurora — Port 3306
- Source — EC2 Security Group

The database was not directly exposed to the internet. Only the EC2 Security Group was allowed to communicate with Aurora on port 3306.

---

## 🛠️ Implementation

### 1. Launched an EC2 Instance

An Ubuntu EC2 instance was launched to host the PHP web application.

### 2. Created an EC2 Security Group

A Security Group was created for the EC2 instance.

The required inbound rules were configured for:

- SSH — Port 22
- HTTP — Port 80

### 3. Connected to the EC2 Instance

The EC2 instance was accessed using SSH.

### 4. Installed Apache

Apache was installed and configured as the web server.

### 5. Tested Apache

The Apache web server was tested by accessing the EC2 public IP address.

The default Apache page confirmed that the web server was working correctly.

### 6. Installed PHP

PHP was installed on the EC2 instance along with the required packages for MySQL connectivity.

### 7. Created a PHP Test Page

A PHP test page was created to verify that PHP was working correctly with Apache.

### 8. Created Aurora MySQL

An Amazon Aurora MySQL database was created to store the application's data.

### 9. Created a MySQL Security Group

A separate Security Group was created for Aurora.

The inbound rule allowed:

- Type: MySQL/Aurora
- Port: 3306
- Source: EC2 Security Group

This allowed EC2 to communicate with Aurora securely.

### 10. Retrieved the Aurora Endpoint

The Aurora endpoint was obtained and used to establish the database connection from the EC2 instance.

### 11. Installed MySQL Client and Connected EC2 to Aurora

The MySQL client was installed on the EC2 instance.

The connection to Aurora was established using:

`mysql -h YOUR-AURORA-ENDPOINT -u admin -p`

The Aurora MySQL database was successfully accessed from EC2.

### 12. Created Database and Tables

A database named `webapp` was created.

The database contains:

- `users`
- `students`

The `students` table was used to store student information such as:

- ID
- Name
- Email
- Course

### 13. Tested Database Insertion

Student data was inserted into the Aurora MySQL database.

The inserted records were then retrieved and displayed through the web application.

This confirmed successful communication between:

EC2 → PHP → Aurora MySQL

---

## 🧪 Testing

The web application and database connection were tested through the following steps:

- Verified that the EC2 instance was accessible.
- Verified that Apache was running.
- Verified that PHP was working.
- Accessed the web application through the EC2 public IP.
- Connected to Aurora using the MySQL client.
- Accessed the `webapp` database.
- Verified the `users` and `students` tables.
- Inserted student records into the database.
- Retrieved and displayed database records through the web application.

---

## 📊 Database Structure

**Database:** `webapp`

**Tables:**

- `users`
- `students`

**Students table:**

- `id`
- `name`
- `email`
- `course`

The database was hosted on Amazon Aurora MySQL, while the PHP application running on EC2 was responsible for interacting with the database.

---

## 📸 Screenshots

### 1. EC2 Setup

**Launched EC2 Instance**

![Launched EC2 Instance](screenshots/01-launched-ec2-instance.png)

**Created EC2 Security Group**

![Created EC2 Security Group](screenshots/02-%20created-ec2-security-group.png)

**Connected to EC2 Using SSH**

![SSH into EC2 Instance](screenshots/03-ssh-into-ec2-instance.png)

### 2. Web Server Configuration

**Installed Apache**

![Installed Apache](screenshots/04-installed-apache.png)

**Tested Apache**

![Tested Apache](screenshots/05-tested-apache.png)

**Installed PHP**

![Installed PHP](screenshots/06-installed-php.png)

**Created PHP Test Page**

![Created PHP Test Page](screenshots/07-created-php-test-page.png)

### 3. Aurora MySQL Setup

**Created Aurora MySQL**

![Created Aurora MySQL](screenshots/08-created-aurora-mysql.png)

**Created MySQL Security Group**

![Created MySQL Security Group](screenshots/09-created-mysql-security-group.png)

**Retrieved Aurora Endpoint**

![Aurora Endpoint](screenshots/10-aurora-endpoint.png)

### 4. EC2–Aurora Connectivity

**Installed MySQL Client and Connected EC2 to Aurora**

![MySQL Client and EC2 Aurora Connection](screenshots/11-installed-mysql-client-and-connected-ec2.png)

### 5. Database Configuration & Testing

**Created Database and Table**

![Created Database and Table](screenshots/12-created-database-and-table.png)

**Tested Database Insertion**

![Tested Database Insertion](screenshots/13-tested-database-insertion.png)

---

## 🔒 Security Concept

This project demonstrated secure communication between a web server and a managed database.

EC2  
↓  
Apache + PHP  
↓  
Security Group  
↓  
Aurora MySQL

The Aurora database was protected using a Security Group that allowed MySQL traffic only from the EC2 Security Group.

This approach avoids exposing the database directly to the public internet.

---

## 📚 Key Learnings

- Learned how to deploy a web application on Amazon EC2.
- Learned how to configure Apache as a web server.
- Practiced installing and configuring PHP.
- Learned how to create and configure Amazon Aurora MySQL.
- Understood EC2-to-Aurora connectivity.
- Learned how Security Groups control database access.
- Practiced configuring MySQL port 3306 securely.
- Learned how to create databases and tables in Aurora.
- Practiced inserting and retrieving database records.
- Learned how a PHP application communicates with a MySQL database.
- Troubleshot PHP, MySQL, and HTTP 500 errors.
- Understood the architecture of a basic AWS web application.

---

## 📌 Project Status

**Completed ✅**

This project successfully demonstrated the deployment of a PHP web application on Amazon EC2 and its connection to an Amazon Aurora MySQL database using secure Security Group configuration.

The application successfully inserted and retrieved data from the Aurora database.
