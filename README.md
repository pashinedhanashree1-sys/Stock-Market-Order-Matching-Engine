# Stock Market Order Matching Engine

A full-stack stock market simulation platform designed to replicate the core functionalities of a stock exchange. The system implements efficient order matching using heap-based data structures, concurrent order processing, secure authentication, and automated trade execution.

## Features

- Buy and sell order placement
- Heap-based order matching engine
- Price-Time Priority matching algorithm
- Partial and complete order execution
- Concurrent order processing
- Dynamic simulated stock price updates
- Portfolio and balance management
- Trade history and transaction tracking
- Prevention of overspending and overselling
- JWT-based authentication
- RESTful API architecture
- Persistent data storage using MySQL

## Tech Stack

| Category | Technologies |
|----------|-------------|
| Backend | Java, Spring Boot |
| Database | MySQL |
| ORM | Spring Data JPA, Hibernate |
| Security | Spring Security, JWT |
| API | RESTful APIs |
| Build Tool | Maven |
| Data Structures | PriorityQueue, Min-Heap, Max-Heap, ConcurrentHashMap |
| Concurrency | Multithreading, Synchronization |

## System Architecture

```text
                 Frontend
                     |
                     v
                REST APIs
                     |
                     v
           JWT Authentication
                     |
                     v
              Service Layer
                     |
                     v
          Order Matching Engine
              /           \
         Buy Orders     Sell Orders
          Max-Heap       Min-Heap
              \           /
               Trade Execution
                     |
                     v
          Portfolio and Balance
                Management
                     |
                     v
            JPA / Hibernate
                     |
                     v
                  MySQL
```

## Order Matching Algorithm

The engine uses two priority queues to maintain buy and sell orders for each stock.

### Buy Order Book

- Implemented using a Max-Heap.
- Orders with higher bid prices receive higher priority.
- Orders with the same price are prioritized by arrival time.

### Sell Order Book

- Implemented using a Min-Heap.
- Orders with lower asking prices receive higher priority.
- Orders with the same price are prioritized by arrival time.

### Matching Conditions

A trade can be executed when:

```text
Highest Buy Price >= Lowest Sell Price
```

The executed quantity is determined by:

```text
Trade Quantity = min(Buy Quantity, Sell Quantity)
```

The engine supports partial execution, allowing remaining order quantities to participate in subsequent trades.

## Time Complexity

| Operation | Time Complexity |
|-----------|----------------|
| Insert order into heap | O(log N) |
| Retrieve highest-priority order | O(1) |
| Remove highest-priority order | O(log N) |
| Hash-based order book lookup | O(1) average |

The total matching complexity depends on the number of orders processed during trade execution.

## Operating System Concepts

The project incorporates practical Operating System concepts to support concurrent trading operations.

- **Multithreading:** Supports concurrent order processing.
- **Synchronization:** Coordinates access to shared resources.
- **Concurrency Control:** Reduces race conditions during simultaneous trading operations.
- **Thread Safety:** Uses concurrent data structures to manage shared order books.

## Database Management

MySQL is used to maintain persistent trading data, including:

- User accounts
- Stock information
- Buy and sell orders
- Executed trades
- User portfolios
- Account balances

Spring Data JPA and Hibernate are used for database interaction and object-relational mapping.

## Security

The application uses JWT-based authentication to secure trading operations.

- User authentication
- Token-based authorization
- Protected REST API endpoints
- Environment-based credential management
- Balance and stock ownership validation

## Getting Started

### Prerequisites

- Java 21
- Maven
- MySQL
- Git

### 1. Clone the repository

```bash
git clone https://github.com/pashinedhanashree1-sys/Stock-Market-Order-Matching-Engine.git

cd Stock-Market-Order-Matching-Engine
```

### 2. Create the MySQL database

```sql
CREATE DATABASE stock_exchange_db;
```

### 3. Configure environment variables

Set the following environment variables before running the application:

```text
DB_USERNAME=your_mysql_username
DB_PASSWORD=your_mysql_password
JWT_SECRET=your_jwt_secret
```

### 4. Run the backend

Navigate to the directory containing `pom.xml` and execute:

```bash
mvn spring-boot:run
```

The backend server runs at:

```text
http://localhost:8080
```

## Future Enhancements

- WebSocket-based live market updates
- Advanced order types
- Market depth visualization
- Redis-based caching
- Kafka-based event-driven architecture
- Docker containerization
- Cloud deployment
- Performance and load testing

## Learning Outcomes

This project demonstrates the practical application of:

- Data Structures and Algorithms
- Object-Oriented Programming
- Operating Systems
- Database Management Systems
- Backend Development
- REST API Design
- Authentication and Authorization
- System Design
- Concurrent Programming

## Disclaimer

This project is developed for educational and simulation purposes. It does not execute real financial transactions or connect to a live stock exchange.

## Author

**Dhanashree Pashine**

GitHub: [pashinedhanashree1-sys](https://github.com/pashinedhanashree1-sys)
