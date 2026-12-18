# 🏦 BankFlow – Digital Banking System

BankFlow is a full-stack digital banking application that enables users to manage bank accounts, perform financial transactions, and monitor transaction history through an interactive dashboard.

## Dashboard Preview

![BankFlow Dashboard](BankFlow-Frontend/src/assets/dashboard.png)

## Features

- User registration and login
- JWT-based authentication
- Bank account management
- Transaction PIN creation and update
- Cash deposit and withdrawal
- Fund transfer between accounts
- Balance inquiry
- Transaction history and filtering
- Transaction visualization using charts
- Excel export of transaction history

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | Angular, TypeScript, HTML5, CSS3, Tailwind CSS |
| Backend | Java 17, Spring Boot, Spring Security |
| Database | PostgreSQL |
| ORM | Hibernate, Spring Data JPA |
| Authentication | JWT |
| API | RESTful Web Services |
| Build Tools | Maven, npm |
| Testing Tools | Postman |
| Version Control | Git, GitHub |

## Project Architecture

Angular Frontend → REST API → Spring Boot Backend → PostgreSQL Database

The backend follows a layered architecture to separate controllers, business logic, and database operations.

## Getting Started

### Prerequisites

- Java 17
- Node.js and npm
- PostgreSQL
- Git

### Clone the Repository

```bash
git clone https://github.com/habibsaeed06/BankFlow.git
cd BankFlow
```

### Backend Setup

1. Create a PostgreSQL database named `bankingapp`.
2. Navigate to the backend directory.
3. Copy `application.properties.sample` to `application.properties` inside `src/main/resources`.
4. Configure the database credentials and required environment variables, including `JWT_SECRET`.
5. Start the Spring Boot application.

```powershell
cd BankFlow-Backend
.\mvnw.cmd spring-boot:run
```

Backend URL: `http://localhost:8180`

### Frontend Setup

Open a separate terminal from the project root.

```bash
cd BankFlow-Frontend
npm ci
npm start
```

Frontend URL: `http://localhost:4200`

## Testing

The following core functionalities were manually tested using Postman and the application interface:

- User registration and authentication
- PIN management
- Deposit and withdrawal
- Fund transfer
- Insufficient balance validation
- Invalid token handling
- Account balance verification
- Transaction history

## Security and Project Status

Sensitive configuration files are excluded from version control. Database credentials and JWT secrets should be configured locally.

This project is intended for educational and portfolio purposes. Dependency security updates and external service configuration remain pending. It is not intended for production banking or real financial transactions.

## Acknowledgements

BankFlow is adapted and customized from the following open-source projects by Abhishek Tiwari:

- [BankingPortal-API](https://github.com/abhi9720/BankingPortal-API)
- [BankingPortal-UI](https://github.com/abhi9720/BankingPortal-UI)

## Maintainer

**Habibsaeed Mukebil**

[GitHub Profile](https://github.com/habibsaeed06)