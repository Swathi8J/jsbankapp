# 🏦 JS Bank App

A Spring Boot banking application with H2 in-memory database.

## 📋 Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Running the Application](#running-the-application)
- [API Endpoints](#api-endpoints)
- [H2 Database Console](#h2-database-console)
- [Build](#build)

---

## Overview

**JS Bank App** is a RESTful banking application built with Spring Boot. It supports core banking operations such as account management and transactions, backed by an H2 in-memory database for easy development and testing.

---

## Tech Stack

| Technology       | Version       |
|------------------|---------------|
| Java             | 17+           |
| Spring Boot      | 3.x           |
| Spring Data JPA  | —             |
| H2 Database      | In-memory      |
| Maven            | Wrapper (mvnw) |

---

## Project Structure

```
jsbankapp/
├── .mvn/wrapper/          # Maven wrapper configuration
├── src/
│   ├── main/
│   │   ├── java/          # Application source code
│   │   └── resources/     # application.properties, data.sql
│   └── test/              # Unit and integration tests
├── .gitattributes
├── .gitignore
├── mvnw                   # Maven wrapper (Linux/Mac)
├── mvnw.cmd               # Maven wrapper (Windows)
└── pom.xml                # Project dependencies
```

---

## Getting Started

### Prerequisites

- Java 17 or higher
- Git

### Clone the Repository

```bash
git clone https://github.com/Swathi8J/jsbankapp.git
cd jsbankapp
```

---

## Running the Application

### On Linux / macOS

```bash
./mvnw spring-boot:run
```

### On Windows

```cmd
mvnw.cmd spring-boot:run
```

The application will start at: `http://localhost:8080`

---

## API Endpoints

| Method | Endpoint                  | Description              |
|--------|---------------------------|--------------------------|
| GET    | `/api/accounts`           | Get all accounts         |
| GET    | `/api/accounts/{id}`      | Get account by ID        |
| POST   | `/api/accounts`           | Create a new account     |
| PUT    | `/api/accounts/{id}`      | Update account details   |
| DELETE | `/api/accounts/{id}`      | Delete an account        |
| POST   | `/api/accounts/deposit`   | Deposit funds            |
| POST   | `/api/accounts/withdraw`  | Withdraw funds           |
| POST   | `/api/accounts/transfer`  | Transfer between accounts|

> ⚠️ Endpoints may vary based on the actual implementation. Update this section to reflect your controllers.

---

## H2 Database Console

The H2 in-memory database console is accessible during development at:

```
http://localhost:8080/h2-console
```

**Default connection settings:**

| Field       | Value                    |
|-------------|--------------------------|
| JDBC URL    | `jdbc:h2:mem:testdb`     |
| Username    | `sa`                     |
| Password    | *(leave blank)*          |

> These values can be configured in `src/main/resources/application.properties`.

---

## Build

To build the project into a JAR file:

```bash
./mvnw clean package
```

Run the JAR:

```bash
java -jar target/jsbankapp-0.0.1-SNAPSHOT.jar
```

---

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## Author

**Swathi8J** — [GitHub Profile](https://github.com/Swathi8J)

---

## License

This project is open source. Add a `LICENSE` file to specify the license terms.
