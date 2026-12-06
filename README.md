# E-Commerce Backend

A backend application for an e-commerce platform, built with Java and Spring Boot.

The idea behind this project is to build more than a collection of CRUD endpoints. I want to understand how the backend of an online store works in practice - from managing products and customer accounts to handling shopping carts, orders, and inventory.

The project is an opportunity to apply backend development concepts to a realistic business scenario, with particular attention to security, data management, and maintainable code.

## What I'm Building

The application is designed around two main roles:

- **Customer:** Browse products, manage a shopping cart, and place and track orders.
- **Admin:** Manage products, organize categories, and oversee order operations.

### Core Functionality

- **Authentication & Authorization** – User registration and login, JWT-based authentication, and role-based access control.
- **Product Management** – Product creation, updates, deletion, and category organization.
- **Shopping Cart** – Add products, update quantities, and manage cart items.
- **Order Management** – Convert shopping carts into orders and manage order statuses.
- **Inventory Management** – Keep product stock consistent throughout the ordering process.

The intended order lifecycle includes:

`PENDING → PAID → SHIPPED → DELIVERED`

Orders can also be cancelled where applicable.

## Technical Stack

| Technology | Purpose |
|---|---|
| Java | Core programming language |
| Spring Boot | Application framework |
| Spring Web MVC | REST API development |
| Spring Data JPA | Database access and persistence |
| Spring Security | Authentication and authorization |
| JWT | Token-based authentication |
| PostgreSQL | Relational database |
| Flyway | Database schema versioning |
| MapStruct | Object mapping |
| Bean Validation | Request validation |
| SpringDoc OpenAPI | API documentation |
| Maven | Dependency and build management |
| Docker & Docker Compose | Application containerization and environment setup |

## Engineering Approach

Some of the main areas I'm focusing on while developing this project:

- Separating responsibilities between controllers, services, and repositories.
- Keeping API request and response models separate from persistence entities.
- Applying authentication and authorization at the appropriate levels.
- Managing relational data and entity relationships with JPA.
- Handling validation and application errors consistently.
- Managing database schema changes through Flyway migrations.
- Using Docker Compose to run the application alongside PostgreSQL.

## Running the Project

### Prerequisites

- Java 21
- Docker and Docker Compose
- Git

### 1. Clone the repository

```bash
git clone https://github.com/NourAldeen001/ecommerce-backend.git

cd ecommerce-backend
```

### 2. Configure environment variables

Create a `.env` file in the project root:

```env
POSTGRES_USERNAME=postgres
POSTGRES_PASSWORD=your_password

JWT_SECRET=your_secret_key
JWT_EXPIRATION=86400000
```

Use a secure secret for JWT signing and keep your `.env` file out of version control.

### 3. Start the application

```bash
docker compose up --build
```

Docker Compose starts PostgreSQL and the Spring Boot application, with the application waiting for the database health check.

### 4. Access the application

The application runs at:

```text
http://localhost:8080
```

API documentation (when the application is running):

```text
http://localhost:8080/swagger-ui/index.html
```

Health check:

```text
http://localhost:8080/actuator/health
```

## Project Status

This project is being developed incrementally. The focus is on building a reliable backend foundation and implementing e-commerce workflows while improving the design and maintainability of the application.

## Why This Project?

I chose an e-commerce system because it brings several important backend concepts together in one place.

It gives me the opportunity to work with real business rules, relational database design, security, and workflows where different parts of the system depend on each other.

More importantly, it helps me move beyond implementing individual endpoints and think about how the application should behave as a complete system.
