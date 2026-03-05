# Banking Application

A simple **Banking Application** that allows users to manage accounts, perform transactions (deposit, withdraw, transfer), and view balance and transaction history.

The project is built with:

* **Backend:** Java Spring Boot
* **Database:** H2 (in-memory)
* **Database Migration:** Liquibase
* **Authentication:** JWT
* **Testing:** Integration tests using MockMvc
* **Frontend:** AngularJS (1.x) + Bootstrap

---

# Architecture

The application follows a **classic layered architecture**:

```
AngularJS Frontend
        |
        v
Spring Boot REST API
        |
        v
Service Layer
        |
        v
Repository Layer (JPA)
        |
        v
H2 In-Memory Database
```

---

# Tech Stack

## Backend

* Java
* Spring Boot
* Spring Security
* JWT Authentication
* Spring Data JPA
* Liquibase
* H2 In-Memory Database
* MockMvc Integration Testing
* OpenAPI / Swagger

## Frontend

* AngularJS 1.8
* Angular Resource
* Angular Route
* Bootstrap 5
* jQuery

---

# Features

## User Management

* Login with username/password
* JWT-based authentication
* Change user password
* Fetch user by account ID or username

## Account Management

* Create account
* Update account
* Delete account
* Search accounts by name
* Get account by ID

## Transactions

* Deposit money
* Withdraw money
* Transfer money between accounts
* View transaction history

## Balance Management

* View latest balance for an account
* View balance history
* View latest balances for all accounts

---

# API Base URL

```
http://localhost:9080/bankingapp
```

---

# Authentication

The application uses **JWT authentication**.

### Login

```
POST /login
```

Content-Type:

```
application/x-www-form-urlencoded
```

Example:

```
username=admin
password=admin
```

Response returns a **JWT token** that must be included in requests.

```
Authorization: Bearer <JWT_TOKEN>
```

---

# Main API Endpoints

## Accounts

### Create Account

```
POST /api/v1/accounts
```

### Get Account By ID

```
GET /api/v1/accounts/{id}
```

### Search Accounts

```
GET /api/v1/accounts?name={name}
```

### Update Account

```
PUT /api/v1/accounts/{id}
```

### Delete Account

```
DELETE /api/v1/accounts/{id}
```

---

## Users

### Get User By Account ID

```
GET /api/v1/users?accountId={id}
```

### Get User By Username

```
GET /api/v1/users/findByUname?uname={username}
```

### Change Password

```
PUT /api/v1/users/changePassword?accountId={id}
```

---

## Transactions

### Deposit / Withdraw

```
POST /api/v1/transactions?accountId={id}
```

Body example:

```
{
  "date": "2024-01-01",
  "description": "Deposit",
  "amount": 100,
  "debitCreditIndicator": "CREDIT"
}
```

### Transfer Money

```
POST /api/v1/transactions/transfer?fromAccountId={id}&toAccountId={id}
```

Body:

```
100
```

### Get All Transactions

```
GET /api/v1/transactions
```

### Transaction History

```
GET /api/v1/transactions/transaction-history?accountId={id}
```

---

## Balances

### Get Latest Balance

```
GET /api/v1/balances?accountId={id}
```

### Get Balance History

```
GET /api/v1/balances/balance-history?accountId={id}
```

### Get Latest Balances

```
GET /api/v1/balances/latest
```

---

# Running the Application

## Backend

Requirements:

* Java 17+
* Maven

Run:

```
mvn spring-boot:run
```

Server starts at:

```
http://localhost:9080/bankingapp
```

---

## Frontend

Requirements:

* Node.js
* npm

Install dependencies:

```
npm install
```

Run frontend:

```
npm start
```

Frontend will be available at:

```
http://localhost:8080
```

Requests are proxied to the backend at:

```
http://localhost:9080
```

---

# Database

The application uses an **H2 in-memory database**.

Liquibase is used to manage database schema and initial data.

Database is recreated every time the application starts.

---

# Testing

Integration tests are implemented using **Spring MockMvc**.

Tests cover:

* Controllers
* API endpoints
* Request/response validation
* Security behavior

Run tests with:

```
mvn test
```

---

# Project Structure

```
bankingapp
 ├── controller
 ├── service
 ├── repository
 ├── entity
 ├── security
 ├── config
 ├── liquibase
 └── tests
```

Frontend:

```
bankingapp-ui
 ├── src
 │   ├── controllers
 │   ├── services
 │   ├── views
 │   └── lib
 └── package.json
```

---

# Future Improvements

* Add Docker support
* Add unit tests for services
* Improve UI with modern Angular/React
* Add pagination and filtering
* Add audit logs

---

If you want, I can also help you create a **much stronger README for recruiters (like senior-level GitHub projects)** with:

* architecture diagram
* API examples with curl
* screenshots
* security explanation
* testing strategy

which makes the project look **10× more professional on GitHub**.
