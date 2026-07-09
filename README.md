# FashionHub 🛍️

FashionHub is a full-stack e-commerce web application developed using Java, JSP, Servlets, JDBC, and MySQL.

The application provides a fashion shopping experience where users can browse products, view product details, register, log in, add products to the cart, and interact with an end-to-end e-commerce system.

## 🚀 Live Demo

FashionHub is deployed as a live cloud web application.

Live Application:

https://fashionhub-cloud.onrender.com/home

## 📌 Project Overview

FashionHub was developed as a full-stack Java web application following the MVC architecture.

Product information is dynamically fetched from a MySQL database using JDBC and displayed on JSP pages.

The application was initially developed and tested using a local Apache Tomcat server and a local MySQL database.

The project was later migrated to a cloud-based deployment architecture.

## ✨ Features

- User Registration
- User Login
- Product Listing
- Product Details
- Category-Based Product Filtering
- Product Search
- Add to Cart
- Wishlist
- Checkout
- Order Management
- User Profile
- Dynamic Product Data
- Cloud Database Integration
- Responsive Fashion E-Commerce Interface

## 🛠️ Technologies Used

### Backend

- Java
- Jakarta Servlets
- JSP
- JDBC
- MVC Architecture

### Frontend

- HTML
- CSS
- JavaScript
- JSP

### Database

- MySQL
- Cloud MySQL Database

### Server

- Apache Tomcat 10.1

### Build Tool

- Apache Maven

### Deployment

- Docker
- Render
- Cloud MySQL Database
- GitHub

## ☁️ Cloud Deployment Architecture

The FashionHub application was migrated from a localhost environment to a cloud-based deployment architecture.

Architecture:

User Browser
      ↓
Render Cloud Web Service
      ↓
Docker Container
      ↓
Apache Tomcat
      ↓
FashionHub Java Web Application
      ↓
JDBC
      ↓
Cloud MySQL Database

The Java application connects to the cloud database using environment variables.

Environment variables used:

DB_URL
DB_USERNAME
DB_PASSWORD

Database credentials are not hardcoded in the Java source code.

## 🔐 Secure Database Configuration

The application uses environment variables for database configuration.

Example:

String url = System.getenv("DB_URL");
String username = System.getenv("DB_USERNAME");
String password = System.getenv("DB_PASSWORD");

This approach prevents cloud database credentials from being stored directly in the GitHub repository.

A local database fallback is also available for development.

## 🗄️ Database Migration

The FashionHub database was initially created using a local MySQL server.

The local database contained tables such as:

- users
- products
- categories
- cart
- wishlist
- addresses
- orders
- order_items
- search_history
- forgot_password

The database was exported using `mysqldump` and imported into a cloud MySQL database.

The deployed Java application now dynamically retrieves product and user data from the cloud database.

## 🐳 Docker Deployment

FashionHub uses a multi-stage Docker build.

The first stage uses Maven to build the Java web application and generate the WAR file.

The second stage deploys the generated WAR file to Apache Tomcat.

Docker deployment flow:

Java Source Code
      ↓
Maven Build
      ↓
FashionHub.war
      ↓
Apache Tomcat
      ↓
ROOT.war
      ↓
Render Cloud Deployment

The application is deployed as the Tomcat ROOT application.

Therefore, the application can be accessed using:

/home

instead of:

/FashionHub/home

## 🔧 Deployment Issues Resolved

During cloud deployment, several real-world deployment issues were identified and resolved.

### MySQL JDBC Driver Issue

Error:

ClassNotFoundException: com.mysql.cj.jdbc.Driver

The Docker deployment was initially copying an old WAR file.

The Dockerfile was updated to use a Maven multi-stage build so that Maven downloads and packages the MySQL JDBC driver inside the WAR file.

### Cloud Database Schema Issue

Error:

Table 'defaultdb.products' doesn't exist

The application was initially connected to the default cloud database.

The database connection URL was updated to connect to the correct `fashionhub` database.

After updating the database environment variable, product data successfully loaded from the cloud MySQL database.

### Product Image Loading

Product image URLs are stored in the MySQL database.

The application dynamically retrieves image URLs from the database and renders them using JSP.

After fixing the cloud database connection, product images successfully loaded in the deployed application.

### Duplicate User Email Handling

The users table contains a unique constraint on the email column.

The database prevents multiple users from registering with the same email address.

Future improvements will include displaying a user-friendly message such as:

"Email already registered"

instead of exposing a database exception.

## 📂 Project Structure

FashionHub
│
├── src/main/java
│   └── com.fashionhub
│       ├── controller
│       ├── dao
│       ├── model
│       └── util
│
├── src/main/webapp
│   ├── css
│   ├── js
│   ├── images
│   └── JSP Pages
│
├── pom.xml
├── Dockerfile
└── README.md

## 💡 What I Learned

Through this project, I gained practical experience in:

- Developing a Java full-stack web application
- Implementing MVC architecture
- Working with JSP and Servlets
- Connecting Java applications to MySQL using JDBC
- Designing DAO classes
- Managing MySQL database tables
- Migrating a local database to a cloud database
- Using environment variables for database credentials
- Building Java WAR files using Maven
- Deploying Java applications using Apache Tomcat
- Creating Docker multi-stage builds
- Deploying Docker applications to Render
- Debugging cloud deployment logs
- Resolving JDBC driver dependency issues
- Resolving cloud database schema configuration issues
- Using Git and GitHub for version control

## 🔮 Future Improvements

- Improve duplicate email validation
- Add secure password hashing
- Improve exception handling
- Add an Admin Dashboard
- Add Vendor Management
- Integrate an online payment gateway
- Add product reviews and ratings
- Improve responsive design
- Add order tracking
- Implement Spring Boot and Hibernate

## 👨‍💻 Developer

**Dheekshith**

Java Full Stack Developer

Skills:

Java | JSP | Servlets | JDBC | MySQL | HTML | CSS | JavaScript | Maven | Apache Tomcat | Docker | Git | GitHub

---

⭐ If you like this project, consider giving the repository a star.
