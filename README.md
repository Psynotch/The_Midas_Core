# Midas Core

**A Java-based financial transaction processing project built as part of the JPMorgan Chase Advanced Software Engineering Virtual Experience Program (Forage).**

---

## Overview

Midas Core is a financial transaction processing application developed as part of the JPMorgan Chase Advanced Software Engineering Forage program.

The project explores core backend engineering concepts involved in building financial systems, including transaction processing, event-driven architecture, message streaming, database persistence, and balance management.

Built with Java and Spring Boot, the application provides the foundation for processing financial transactions and maintaining user account records while integrating with a Kafka-based messaging workflow and an external transaction incentive service.

## Tech Stack

| Technology | Purpose |
|---|---|
| Java 17 | Primary programming language |
| Spring Boot 3.2.5 | Application framework |
| Apache Kafka | Transaction messaging |
| Spring Data | Database persistence |
| JPA / Hibernate | Entity mapping |
| Maven | Build and dependency management |
| JUnit 5 | Testing |

## Project Structure

```text
The_Midas_Core/
│
├── .mvn/
│   └── wrapper/
│
├── services/
│   └── transaction-incentive-api.jar
│
├── src/
│   ├── main/
│   │   └── java/com/jpmc/midascore/
│   │       ├── component/
│   │       │   └── DatabaseConduit.java
│   │       │
│   │       ├── entity/
│   │       │   └── UserRecord.java
│   │       │
│   │       ├── foundation/
│   │       │   ├── Balance.java
│   │       │   └── Transaction.java
│   │       │
│   │       ├── repository/
│   │       │   └── UserRepository.java
│   │       │
│   │       └── MidasCoreApplication.java
│   │
│   └── test/
│       ├── java/com/jpmc/midascore/
│       │   ├── BalanceQuerier.java
│       │   ├── FileLoader.java
│       │   ├── KafkaProducer.java
│       │   ├── UserPopulator.java
│       │   ├── TaskOneTests.java
│       │   ├── TaskTwoTests.java
│       │   ├── TaskThreeTests.java
│       │   ├── TaskFourTests.java
│       │   └── TaskFiveTests.java
│       │
│       └── resources/
│           └── test_data/
│
├── pom.xml
├── mvnw
├── mvnw.cmd
├── application.yml
└── README.md
```

## Core Components

### 1. Transaction Model

The `Transaction` class represents a financial transaction using:

- Sender ID
- Recipient ID
- Transaction amount

It provides the data structure used to represent transactions exchanged through the messaging workflow.

### 2. User Records

The `UserRecord` entity represents a user account and maintains:

- Unique user ID
- User name
- Account balance

It uses JPA annotations to map Java objects to persistent database records.

### 3. Database Integration

The `DatabaseConduit` component provides an abstraction for saving user records through the `UserRepository`.

The repository extends Spring Data's `CrudRepository`, providing standard database operations.

### 4. Kafka Messaging

The project includes a Kafka producer that converts incoming transaction data into `Transaction` objects and publishes them to a configured Kafka topic.

This demonstrates an event-driven approach to handling financial transactions.

### 5. Balance Representation

The `Balance` model represents an account balance returned by the balance-querying service.

The test utilities also include a balance client that communicates with the external service over HTTP.

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Java Development Kit (JDK) 17
- Git
- Apache Maven (optional, as the project includes Maven Wrapper)
- Apache Kafka or the embedded Kafka test environment
- Access to the required transaction incentive service

### Clone the Repository

```bash
git clone https://github.com/Psynotch/The_Midas_Core.git

cd The_Midas_Core
```

### Build the Project

On Linux/macOS:

```bash
./mvnw clean install
```

On Windows:

```bash
mvnw.cmd clean install
```

### Run the Application

```bash
./mvnw spring-boot:run
```

**Configuration note:** The application requires its Spring Boot dependencies and Kafka/database configuration to be present. Verify `pom.xml` and `application.yml` before running; these configuration files are currently minimal in this repository.

## Testing

The project includes task-specific integration tests corresponding to the Forage program:

| Test | Focus |
|---|---|
| Task One | Application startup verification |
| Task Two | Kafka transaction consumption |
| Task Three | User account population and transaction processing |
| Task Four | Further transaction processing and balance verification |
| Task Five | Final account balance queries |

Run an individual test using:

```bash
./mvnw test -Dtest=TaskOneTests
```

Some task tests intentionally remain active while waiting for debugging or transaction inspection. Run them individually rather than assuming the complete test suite will terminate automatically.

## Learning Objectives

This project provides practical exposure to:

- Backend application development with Java and Spring Boot.
- Event-driven systems and asynchronous messaging.
- Apache Kafka integration.
- Database persistence using Spring Data and JPA.
- Financial transaction data modeling.
- Integration testing and debugging.
- Communication between backend services.

## Project Context

This repository is part of the **JPMorgan Chase Advanced Software Engineering Virtual Experience Program**, hosted on Forage.

The program provides practical software engineering exercises based on concepts used in large-scale financial technology systems.

## Author

**Mohammed Owais Shaik**

- GitHub: [@Psynotch](https://github.com/Psynotch)
- Project: [The Midas Core](https://github.com/Psynotch/The_Midas_Core)

---

*Built as part of a hands-on software engineering learning experience.*
