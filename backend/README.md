# BankFlow – Digital Banking System API

BankFlow is a full-stack digital banking application that provides RESTful APIs for account management, authentication, banking transactions, and transaction monitoring.

The backend is built using Java, Spring Boot, Spring Security, Hibernate, and PostgreSQL.

## Features

- User registration
- User authentication using JWT
- Account management
- Account balance inquiry
- Transaction PIN creation and validation
- Transaction PIN update
- Cash deposit
- Cash withdrawal
- Fund transfer between accounts
- Transaction history
- Input validation
- Exception handling

## Technology Stack

| Technology | Purpose |
|------------|---------|
| Java 17 | Backend programming |
| Spring Boot | Application framework |
| Spring Security | Authentication and authorization |
| Spring Data JPA | Database operations |
| Hibernate | Object-relational mapping |
| PostgreSQL | Relational database |
| JWT | Token-based authentication |
| Caffeine | Local application caching |
| Maven | Build and dependency management |
| Postman | REST API testing |

## Backend Architecture

Controller Layer
|
Service Layer
|
Repository Layer
|
PostgreSQL Database

The application follows a layered architecture to separate API handling, business logic, and database operations.

## REST API Overview

### User Management

| Method | Operation |
|--------|-----------|
| POST | Register user |
| POST | User login |
| GET | Retrieve user details |

### Account Management

| Method | Operation |
|--------|-----------|
| GET | Check PIN status |
| POST | Create transaction PIN |
| POST | Update transaction PIN |
| POST | Deposit money |
| POST | Withdraw money |
| POST | Transfer funds |
| GET | Retrieve transaction history |
| GET | Retrieve account details |

## Database

Database name: bankingapp

Database management system: PostgreSQL

Main database entities:

- User
- Account
- Transaction
- Token
- OTP information
- Password reset token

Hibernate manages the database schema in the local development environment.

## Prerequisites

- Java 17
- PostgreSQL
- Maven or Maven Wrapper
- IntelliJ IDEA
- Postman

## Installation and Setup

### 1. Database Setup

Create a PostgreSQL database named:

```sql
CREATE DATABASE bankingapp;
```

### 2. Application Configuration

Configure the following properties in:

src/main/resources/application.properties

```properties
server.port=8180

spring.datasource.url=jdbc:postgresql://localhost:5432/bankingapp
spring.datasource.username=postgres
spring.datasource.password=${DB_PASSWORD}
spring.datasource.driver-class-name=org.postgresql.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect

jwt.secret=${JWT_SECRET}
jwt.expiration=86400000
```

Keep database passwords and JWT secrets outside version control.

### 3. Configure Environment Variables

Open PowerShell in the backend project directory.

Set your database password:

```powershell
$env:DB_PASSWORD = "YOUR_DATABASE_PASSWORD"
```

Generate a JWT secret:

```powershell
$bytes = New-Object byte[] 64
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($bytes)
$env:JWT_SECRET = [Convert]::ToBase64String($bytes)
$rng.Dispose()
```

### 4. Build the Application

```powershell
.\mvnw.cmd clean compile
```

### 5. Start the Backend

Run the following command in the same terminal:

```powershell
.\mvnw.cmd spring-boot:run
```

Backend URL:

http://localhost:8180

Health Check:

http://localhost:8180/actuator/health

### 6. Start the Frontend

Run the Angular frontend application separately.

Frontend URL:

http://localhost:4200

## Authentication

The application uses JWT-based authentication.

Protected API requests require the following HTTP header:

```text
Authorization: Bearer YOUR_JWT_TOKEN
```

## Error Handling

The application handles common banking error scenarios, including:

- Invalid login credentials
- Unauthorized access
- Invalid transaction PIN
- Insufficient account balance
- Invalid transaction amount
- Account not found

## API Testing

The backend has been tested using Postman.

Verified scenarios include:

- Successful user registration
- Successful user login
- Missing authentication token
- Invalid authentication token
- PIN creation and update
- Incorrect PIN validation
- Cash deposit
- Cash withdrawal
- Fund transfer
- Insufficient balance validation
- Account balance verification
- Transaction history retrieval

## Project Customization

- Migrated database configuration from MySQL to PostgreSQL.
- Configured PostgreSQL JDBC connectivity.
- Resolved PostgreSQL reserved table name conflicts.
- Configured environment-based JWT secrets.
- Resolved missing cache configuration.
- Corrected transaction PIN update response.
- Verified database records and banking transactions.
- Integrated and customized the Angular frontend.
- Performed positive and negative API testing.

## Project Maintainer

Habibsaeed Mukebil

## Acknowledgements

This project is adapted from the original BankingPortal projects by abhi9720.

Original repositories:

- https://github.com/abhi9720/BankingPortal-API
- https://github.com/abhi9720/BankingPortal-UI

## Project Status

Core banking operations are functional in the local development environment.

This application is intended for educational and portfolio purposes.

Dependency security review, external service configuration, and production-level financial security validation are pending.
