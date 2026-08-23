# ServiceHub - User Service

## 📌 Overview

The **User Service** is a microservice of the ServiceHub Home Service Request System.

It is responsible for managing user-related functionalities such as:

- User registration
- User login
- User management
- User roles
- Password handling
- User validation

The service uses **MySQL** as its relational database.

---

## 👨‍🎓 Student Information

| Information | Details |
|---|---|
| Student Name | Yashoda Gunawardhana |
| Student ID | 241711077 |
| Project | ServiceHub |
| Microservice | User Service |
| GCP Project ID | Not created yet |

---

## 🛠️ Technology Stack

- Java 25
- Spring Boot 4.1.0
- Spring Cloud 2025.1.2
- Spring Data JPA
- Spring Web MVC
- MySQL
- Spring Cloud Config
- Eureka Client
- Spring Validation
- Spring Security Crypto
- Maven
- Lombok

---

## 🏗️ Architecture

The User Service is part of the ServiceHub microservice architecture.

```
                    ServiceHub Frontend
                           |
                           v
                    API Gateway :8080
                           |
                           v
                    User Service :8081
                           |
                           v
                         MySQL

        +------------------+------------------+
        |                                     |
        v                                     v
 Config Server :8888                  Eureka Server :8761
```

---

## 🗄️ Database

The User Service uses MySQL with Spring Data JPA.

```
User Service
     |
     v
Spring Data JPA
     |
     v
MySQL
```

MySQL stores user-related information such as:

- User details
- Email
- Password
- User role
- Account information

---

## 🔐 Security

The service uses Spring Security Crypto for secure password handling.

Passwords should not be stored as plain text.

---

## 🌐 Service Discovery

The User Service uses Eureka Client to register with the Eureka Server.

```
User Service
     |
     v
Eureka Server :8761
```

This allows other microservices to discover the User Service.

---

## ⚙️ Config Server

The User Service uses Spring Cloud Config for centralized configuration.

```
Config Server :8888
        |
        v
User Service
```

---

## 🚪 API Gateway

External requests are routed through the API Gateway.

```
Frontend
   |
   v
API Gateway :8080
   |
   v
User Service :8081
```

---

## 📁 Project Structure

```
user-service/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   │
│   └── test/
│
├── .gitignore
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Make sure the following are installed:

- Java JDK 25
- MySQL
- Git

The following ServiceHub services should also be running:

- Config Server
- Eureka Server

### 1. Clone the Repository

```bash
git clone https://github.com/yashodha-gunawardana/user-service.git
cd user-service
```

### 2. Configure MySQL

Create the database:

```sql
CREATE DATABASE servicehub_user_db;
```

Configure the database connection using the application configuration / Config Server.

Example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/servicehub_user_db
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD
```

> Do not commit passwords or other sensitive information to GitHub.

### 3. Run the Application

**Windows**

```bash
.\mvnw.cmd spring-boot:run
```

**Linux / macOS**

```bash
./mvnw spring-boot:run
```

---

## 🔨 Build

```bash
.\mvnw.cmd clean package
```

---

## 🧪 Run Tests

```bash
.\mvnw.cmd test
```

---

## 🔌 Service Information

| Property | Value |
|---|---|
| Service Name | user-service |
| Port | 8081 |
| Database | MySQL |
| Database Type | Relational |
| Config Server | 8888 |
| Eureka Server | 8761 |
| API Gateway | 8080 |

---

## 🔗 GitHub Repository

User Service:

https://github.com/yashodha-gunawardana/user-service

---

## 🔄 Git Submodule

This repository is included in the main ServiceHub project as a Git submodule:

```
ServiceHub/
└── backend/
    └── services/
        └── user-service/
```

---

## 📌 Project Status

- Java 25: ✅
- Spring Boot: ✅
- MySQL: ✅
- Spring Data JPA: ✅
- Eureka Client: ✅
- Config Client: ✅
- Validation: ✅
- Password Security: ✅
- GitHub Repository: ✅
- GCP Deployment: ⏳

---

## 👨‍💻 Author

Yashoda Gunawardhana

Student ID: 241711077

Project: ServiceHub - Home Service Request System
