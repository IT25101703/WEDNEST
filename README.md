# WEDNEST
Group ID - 2026-Y2-S1-MLB-B4G2-08

WEDNEST – Wedding Hotel Reservation System

WEDNEST is a web-based Wedding Hotel Reservation System developed as a group project for the SE2030 module. The system is designed to support wedding-related hotel reservation management through a web application.

Project Overview

This project was developed using Java and the Spring Boot framework. It follows a layered architecture with separate components for controllers, services, repositories, models, configuration, and exception handling.

The application is packaged as a WAR file and uses Microsoft SQL Server for database connectivity.

Technology Stack

* Programming Language: Java 17
* Framework: Spring Boot 2.7.18
* Web Framework: Spring MVC
* View Technology: JSP and JSTL
* Database: Microsoft SQL Server
* Database Connectivity: Spring JDBC
* Build Tool: Maven
* Packaging: WAR
* Server: Apache Tomcat

Project Structure

The project follows a layered architecture:

wedding-system/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/wedding/
│       │       └── system/
│       │           ├── config/
│       │           ├── controller/
│       │           ├── exception/
│       │           ├── model/
│       │           ├── repository/
│       │           └── service/
│       │
│       └── ...
│
├── pom.xml
└── README.md

Main Components

Component	Description
Config	Database connection management
Controller	Handles web requests
Service	Contains application service logic
Repository	Handles data access operations
Model	Represents application data
Exception	Handles database-related exceptions

Key Modules

The project includes the following application modules:

* Admin
* Common
* Coordinator
* Couple
* Finance
* Guest
* Hotel Manager
* Vendor
* Vendor Relations

Development Details

* Implemented using an MVC-based architecture.
* Uses Spring JDBC for database operations.
* Uses PreparedStatement and stored procedures for database interaction.
* Includes separate controller, service, repository, and model components.
* Uses JSP and JSTL for web application views.

Getting Started

Prerequisites

Make sure you have the following installed:

* JDK 17
* Apache Maven
* Microsoft SQL Server
* Apache Tomcat (if deploying the WAR file manually)
* An IDE such as IntelliJ IDEA or Eclipse

Clone the Repository

git clone https://github.com/IT25101703/WEDNEST.git

Build the Project

Navigate to the project directory and run:

mvn clean package

The generated WAR file will be available in the target directory.

Note: Configure the database connection settings according to your local SQL Server environment before running the application.

Academic Information

* Project Name: Wedding Hotel Reservation System
* Project Code: SE2030 Group Project
* Project Type: Group Software Development Project

License

This project was developed for academic purposes.
