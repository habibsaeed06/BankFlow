# BankFlow – Digital Banking System

BankFlow is a full-stack digital banking application that allows users to manage bank accounts, perform banking transactions, and monitor their financial activities through a user-friendly web interface.

## Features

- User registration and login
- JWT-based authentication
- Account dashboard
- Account balance inquiry
- Transaction PIN creation and update
- Cash deposit
- Cash withdrawal
- Fund transfer between accounts
- Transaction history
- Transaction filtering
- Dashboard charts
- Excel export of transaction history
- User logout

## Technology Stack

### Frontend

- Angular 18
- TypeScript
- HTML5
- CSS3
- Tailwind CSS
- Chart.js

### Backend

- Java 17
- Spring Boot
- Spring Security
- Spring Data JPA
- Hibernate
- RESTful APIs
- JWT Authentication
- Maven

### Database

- PostgreSQL

### Development Tools

- Visual Studio Code
- IntelliJ IDEA
- Postman
- pgAdmin
- Git and GitHub

## Application Architecture

Angular Frontend
        |
        | REST API / HTTP
        |
Spring Boot Backend
        |
        | JPA / Hibernate
        |
PostgreSQL Database

## Dashboard Preview

![BankFlow Dashboard](src/assets/dashboard.png)

## Prerequisites

- Java 17 or compatible version
- Node.js
- npm
- PostgreSQL
- Running BankFlow backend

## Installation and Setup

### 1. Start the Backend

Configure the PostgreSQL database and JWT environment variable in the backend project.

Start the Spring Boot application.

Backend URL:

http://localhost:8180

### 2. Install Frontend Dependencies

Open the frontend project directory in a terminal.

```bash
npm ci
```

### 3. Start the Frontend

```bash
npm start
```

### 4. Access the Application

Open the following URL in your browser:

http://localhost:4200

## Testing

The application has been tested using Postman and browser-based functional testing.

Tested operations include:

- User registration and authentication
- Invalid token validation
- PIN creation and update
- Invalid PIN validation
- Deposit and withdrawal
- Fund transfer
- Insufficient balance validation
- Transaction history
- Transaction filtering
- Excel export
- Logout

## Project Customization

- PostgreSQL database integration
- Backend configuration improvements
- JWT configuration
- Cache configuration fixes
- API response corrections
- BankFlow branding and favicon
- Dashboard preview customization
- API and functional testing

## Project Maintainer

Habibsaeed Mukebil

## Acknowledgements

BankFlow is adapted from the BankingPortal-UI and BankingPortal-API projects by abhi9720.

Original repositories:

- https://github.com/abhi9720/BankingPortal-UI
- https://github.com/abhi9720/BankingPortal-API

## Project Status

Core banking functionality is operational in the local development environment.

This project is intended for educational and portfolio purposes. Dependency security review and external service configuration are pending.
