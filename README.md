# Employee Management System

## Overview

Employee Management System is a Java-based web application developed using Spring Boot and MySQL. The system enables organizations to efficiently manage employee records through a set of RESTful APIs. It supports employee registration, retrieval, updating, and deletion while ensuring a scalable and maintainable architecture.

## Features

* Add new employee records
* View all employees
* Search employee by ID
* Update employee information
* Delete employee records
* RESTful API implementation
* Database integration using MySQL
* Layered architecture (Controller-Service-Repository)
* Exception handling and validation

## Tech Stack

### Backend

* Java 17
* Spring Boot
* Spring Data JPA
* Hibernate

### Database

* MySQL

### Build Tool

* Maven

### API Testing

* Postman

## Project Structure

```text
employee-management-system
│
├── src/main/java
│   ├── controller
│   ├── service
│   ├── repository
│   ├── model
│   └── EmployeeManagementApplication.java
│
├── src/main/resources
│   ├── application.properties
│
├── pom.xml
└── README.md
```

## Database Schema

### Employee Table

| Field       | Type   |
| ----------- | ------ |
| id          | Long   |
| name        | String |
| email       | String |
| department  | String |
| salary      | Double |
| joiningDate | Date   |

## API Endpoints

### Add Employee

```http
POST /api/employees
```

### Get All Employees

```http
GET /api/employees
```

### Get Employee By ID

```http
GET /api/employees/{id}
```

### Update Employee

```http
PUT /api/employees/{id}
```

### Delete Employee

```http
DELETE /api/employees/{id}
```

## Installation & Setup

### Clone Repository

```bash
git clone https://github.com/yourusername/employee-management-system.git
```

### Navigate to Project

```bash
cd employee-management-system
```

### Configure MySQL Database

Update `application.properties`

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/employee_db
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### Run Application

```bash
mvn spring-boot:run
```

Application will start on:

```text
http://localhost:8080
```

## Future Enhancements

* Employee Login & Authentication
* JWT Security
* Role-Based Access Control
* Department Management
* Leave Management Module
* Attendance Tracking
* Dashboard & Analytics

## Learning Outcomes

* Spring Boot Development
* REST API Design
* Hibernate & JPA Integration
* Database Management with MySQL
* Maven Dependency Management
* Layered Software Architecture

## Author

Vishakha Yeole

B.Tech Information Technology (2026)
