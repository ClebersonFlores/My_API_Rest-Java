# Product Management API

A professional RESTful API developed with Spring Boot 3.4, Spring Data JPA, and PostgreSQL. This API provides comprehensive product and category management with robust security and documentation.

## 🚀 Technologies

- **Java 21**
- **Spring Boot 3.4**
- **Spring Data JPA**
- **Spring Security + JWT (JSON Web Token)**
- **PostgreSQL**
- **Docker & Docker Compose**
- **Lombok**
- **SpringDoc OpenAPI (Swagger)**

## 📦 Features

- **Full CRUD for Products and Categories**
- **JWT-based Authentication**
- **Global Exception Handling** with structured error responses
- **Input Validation** using Jakarta Validation
- **Modern Java Practices** (Records, Streams, etc.)
- **Interactive API Documentation** with Swagger UI
- **Relational Data Mapping** (Many-to-One / One-to-Many)

## ▶️ How to Run

### Prerequisites

- **Java 21+**
- **Maven 3.8+**
- **Docker & Docker Compose**

### 1. Start the Database

The application requires a PostgreSQL instance. You can start one easily using the provided Docker Compose file:

```bash
docker compose up -d
```

This will launch a PostgreSQL container with:
- **Database:** `product_api`
- **User:** `admin`
- **Password:** `password`
- **Port:** `5432`

### 2. Run the Application

You can run the application using Maven:

```bash
mvn spring-boot:run
```

The application will be available at `http://localhost:8080`.

## 🔐 Authentication

To access protected endpoints, you must first authenticate.

### Login

**POST** `/auth/login`
```json
{
  "username": "admin",
  "password": "123456"
}
```

### Using the Token

Include the returned token in the `Authorization` header for subsequent requests:
`Authorization: Bearer {your_token}`

## 📄 API Endpoints

### Authentication
| Method | URL | Description |
|--------|-----|-------------|
| POST | `/auth/login` | Login and obtain JWT token |

### Products
| Method | URL | Description |
|--------|-----|-------------|
| GET | `/products` | List all products |
| GET | `/products/{id}` | Get product by ID |
| POST | `/products` | Create a new product |
| PUT | `/products/{id}` | Update a product |
| DELETE | `/products/{id}` | Delete a product |

### Categories
| Method | URL | Description |
|--------|-----|-------------|
| GET | `/categories` | List all categories |
| GET | `/categories/{id}` | Get category by ID |
| POST | `/categories` | Create a new category |
| PUT | `/categories/{id}` | Update a category |
| DELETE | `/categories/{id}` | Delete a category |

## 📚 Documentation

Interactive API documentation is available via Swagger UI when the application is running:

[http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)
