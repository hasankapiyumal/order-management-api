# Order Management API

A production-ready Spring Boot REST API for managing **Users**, **Products** (with **Categories** and **Tags**), and **Orders** (with inventory stock tracking, tax calculation, and order cancellation/restocking).

---

## Tech Stack

- **Java**: 17
- **Framework**: Spring Boot 4.0.1 (Spring Web MVC, Spring Data JPA, Spring Validation, Spring Boot Actuator)
- **Database**: MySQL (`mysql-connector-j`)
- **Object Mapping**: MapStruct 1.6.3 + Lombok (`lombok-mapstruct-binding` 0.2.0)
- **Build Tool**: Maven (with Maven Wrapper `3.9.12`)
- **Logging**: SLF4J / Logback with MDC `X-Request-Id` correlation and rolling log files

---

## Key Features

- **RESTful Resource Design**: Plural resource nouns (`/api/users`, `/api/products`, `/api/orders`, also aliased under `/api/v1/...`) with proper HTTP semantics (`POST` `201 Created` with `Location` header, `PUT` full replacement, `PATCH` partial updates, `DELETE` `204 No Content`).
- **Dynamic Filtering, Pagination & Sorting**: Composable Spring Data JPA `Specification<T>` filters across Users, Products, and Orders with `@EntityGraph` fetching to avoid `N+1` queries and lazy-loading issues (`spring.jpa.open-in-view=false`), plus capped page size (`max-page-size=100`).
- **DTO Separation & Validation**: Immutable Java `record` DTOs for all requests and responses, validated with Jakarta Bean Validation (`@NotBlank`, `@Email`, `@Pattern`, `@DecimalMin`, `@Digits`, `@Valid`, etc.) and mapped via compile-time MapStruct mappers.
- **Transactional Integrity & Concurrency Safety**:
  - Class-level `@Transactional(readOnly = true)` on services with explicit `@Transactional(rollbackFor = Exception.class)` on all write operations to prevent partial commits on checked exceptions.
  - Optimistic locking (`@Version`) on `Product` stock updates, mapped to `409 Conflict`.
- **Observability & Logging**:
  - Reads `X-Request-Id` from incoming headers (or generates a UUID if omitted), binds it to SLF4J `MDC`, echoes it in the response header, and logs request lifecycle + duration.
  - Rotating file logs written to `logs/order-management-api.log`.
- **Centralized Exception Handling**: Consistent `ErrorResponse` JSON structure for `400`, `404`, `409`, and `500` responses via `@RestControllerAdvice`.

---

## Project Structure

```text
src/main/java/lk/bci/ordermanagementapi/
├── OrderManagementApiApplication.java
├── config/
│   ├── OrderProperties.java             # Binds app.order.* properties
│   ├── RequestIdFilter.java             # X-Request-Id header -> MDC + request/response logging
│   └── RequestIdControllerAdvice.java   # Ensures @RequestHeader("X-Request-Id") is in MDC
├── controller/
│   ├── UserController.java
│   ├── ProductController.java
│   └── OrderController.java
├── dto/
│   ├── request/                         # Create, Update, Patch, Stock & Filter request records
│   └── response/                        # Resource responses, ApiResponse<T>, ErrorResponse
├── entity/
│   ├── User.java
│   ├── UserProfile.java
│   ├── Category.java
│   ├── Tag.java
│   ├── Product.java
│   ├── Order.java
│   ├── OrderItem.java
│   └── OrderStatus.java                 # PENDING, CONFIRMED, CANCELLED
├── exception/
│   ├── GlobalExceptionHandler.java
│   ├── ResourceNotFoundException.java
│   ├── DuplicateResourceException.java
│   ├── InsufficientStockException.java
│   └── OrderStateConflictException.java
├── mapper/                              # MapStruct @Mapper interfaces
│   ├── UserMapper.java
│   ├── CategoryMapper.java
│   ├── TagMapper.java
│   ├── ProductMapper.java
│   └── OrderMapper.java
├── repository/                          # JpaRepository + JpaSpecificationExecutor + Specifications
│   ├── UserServiceRepo.java
│   ├── UserSpecification.java
│   ├── CategoryRepository.java
│   ├── TagRepository.java
│   ├── ProductRepository.java
│   ├── ProductSpecification.java
│   ├── OrderRepository.java
│   └── OrderSpecification.java
└── service/
    ├── UserService.java
    ├── ProductService.java
    └── OrderService.java
```

---

## Domain Model

```mermaid
erDiagram
    USERS ||--o| USER_PROFILE : has
    USERS ||--o{ ORDERS : places
    CATEGORY ||--o{ PRODUCT : contains
    PRODUCT }o--o{ TAGS : tagged_with
    ORDERS ||--|{ ORDER_ITEMS : includes
    PRODUCT ||--o{ ORDER_ITEMS : referenced_by

    USERS {
        Long id PK
        String name
        String email UK
        LocalDateTime created_at
    }
    USER_PROFILE {
        Long id PK
        String phone
        String address
        Long user_id FK
    }
    CATEGORY {
        Long id PK
        String name UK
    }
    TAGS {
        Long id PK
        String name
    }
    PRODUCT {
        Long id PK
        String name
        BigDecimal price
        int stock
        Long category_id FK
        Long version
    }
    ORDERS {
        Long id PK
        Long user_id FK
        OrderStatus status
        BigDecimal totalAmount
        LocalDateTime created_at
    }
    ORDER_ITEMS {
        Long id PK
        Long order_id FK
        Long product_id FK
        int quantity
        BigDecimal unitPrice
    }
```

---

## Prerequisites

- **JDK 17+** (Java 17 or 21 recommended)
- **MySQL 8.x** running locally (or accessible via JDBC)
- **Maven** (optional — the bundled Maven Wrapper `./mvnw` / `mvnw.cmd` is included)

---

## Getting Started

### 1. Create the Database

Create a MySQL database named `shops`:

```sql
CREATE DATABASE IF NOT EXISTS shops;
```

### 2. Configure Database Credentials

Update `src/main/resources/application-dev.properties` (or override via environment variables) with your MySQL credentials:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/shops
spring.datasource.username=<your-mysql-username>
spring.datasource.password=<your-mysql-password>
```

### 3. Build & Run

**Windows (PowerShell / CMD):**

```powershell
.\mvnw.cmd clean spring-boot:run
```

**macOS / Linux:**

```bash
./mvnw clean spring-boot:run
```

The API starts on **`http://localhost:8080`** by default (active profile: `dev`).

### 4. Run Tests

```powershell
.\mvnw.cmd test
```

---

## Configuration

Key settings in `src/main/resources/application.properties`:

| Property | Default | Description |
| :--- | :--- | :--- |
| `server.port` | `8080` | HTTP server port |
| `spring.profiles.active` | `dev` | Active Spring profile (`dev` or `prod`) |
| `spring.jpa.hibernate.ddl-auto` | `update` | Hibernate schema auto-update |
| `spring.jpa.open-in-view` | `false` | Disables Open Session in View for predictable query performance |
| `app.order.max-items-per-order` | `10` | Maximum number of line items allowed per order |
| `app.order.tax-rate` | `0.08` | Tax rate applied to order totals (8%) |
| `spring.data.web.pageable.default-page-size` | `10` | Default page size for paginated endpoints |
| `spring.data.web.pageable.max-page-size` | `100` | Maximum page size cap |
| `logging.pattern.level` | `%5p [X-Request-Id:%X{X-Request-Id}]` | Includes request correlation ID in every log line |
| `logging.file.name` | `logs/order-management-api.log` | Rolling log file path (`10MB` max size, `7` days history) |
| `management.endpoints.web.exposure.include` | `health,info,metrics,beans,env` | Exposed Spring Boot Actuator endpoints |

---

## API Reference

> **Base Paths**: All endpoints are exposed under `/api/...` and aliased under `/api/v1/...`.
> **Correlation Header**: Pass an optional `X-Request-Id` header on any request to trace logs end-to-end; if omitted, the server generates a UUID and returns it in the `X-Request-Id` response header.

### Users (`/api/users`)

| Method | Endpoint | Description | Success | Errors |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/users` | Create a new user (with optional profile) | `201 Created` | `400`, `409` |
| `GET` | `/api/users` | List users (filtered, paged, sorted) | `200 OK` | — |
| `GET` | `/api/users/{id}` | Get user by ID | `200 OK` | `404` |
| `PUT` | `/api/users/{id}` | Full replacement of user | `200 OK` | `400`, `404`, `409` |
| `PATCH` | `/api/users/{id}` | Partial update of user | `200 OK` | `400`, `404`, `409` |
| `DELETE` | `/api/users/{id}` | Delete user by ID | `204 No Content` | `404` |
| `GET` | `/api/users/{userId}/orders` | List orders for a specific user (supports order filters) | `200 OK` | `404` |

**Dynamic Filter Query Params (`GET /api/users`)**:
`name`, `email`, `phone`, `address`, `createdAfter` (ISO-8601), `createdBefore` (ISO-8601), `page`, `size`, `sort`

**Example — Create User (`POST /api/users`)**:
```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "profile": {
    "phone": "+94771234567",
    "address": "123 Galle Road, Colombo"
  }
}
```

---

### Products (`/api/products`)

| Method | Endpoint | Description | Success | Errors |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/products` | List products (filtered, paged, sorted) | `200 OK` | — |
| `GET` | `/api/products/{id}` | Get product by ID | `200 OK` | `404` |
| `POST` | `/api/products` | Create a new product | `201 Created` | `400` |
| `PUT` | `/api/products/{id}` | Full replacement of product | `200 OK` | `400`, `404` |
| `PATCH` | `/api/products/{id}` | Partial update of product | `200 OK` | `400`, `404` |
| `PATCH` | `/api/products/{id}/stock` | Adjust product stock (relative delta or absolute) | `200 OK` | `400`, `404`, `409` |
| `DELETE` | `/api/products/{id}` | Delete product by ID | `204 No Content` | `404` |

**Dynamic Filter Query Params (`GET /api/products`)**:
`name`, `categoryId`, `categoryName`, `tagId`, `tag`, `minPrice`, `maxPrice`, `inStock`, `page`, `size`, `sort`

**Example — Create Product (`POST /api/products`)**:
```json
{
  "name": "Wireless Headphones",
  "price": 149.99,
  "stock": 50,
  "categoryId": 1,
  "tagIds": [1, 2]
}
```

**Example — Adjust Stock (`PATCH /api/products/{id}/stock`)**:
Supports relative adjustment (`quantityChange`, `delta`, or `quantity`) or absolute stock (`stock`):
```json
{
  "quantityChange": -5
}
```
```json
{
  "stock": 100
}
```

---

### Orders (`/api/orders`)

| Method | Endpoint | Description | Success | Errors |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/orders` | Place a new order (validates stock, deducts inventory, applies tax) | `201 Created` | `400`, `404`, `409` |
| `GET` | `/api/orders` | List orders (filtered, paged, sorted) | `200 OK` | — |
| `GET` | `/api/orders/{id}` | Get order by ID | `200 OK` | `404` |
| `PATCH` | `/api/orders/{id}` | Update order status (`PENDING`, `CONFIRMED`, `CANCELLED`) | `200 OK` | `400`, `404`, `409` |
| `PATCH` | `/api/orders/{id}/cancel` | Cancel order and restock all order items | `200 OK` | `404`, `409` |

**Dynamic Filter Query Params (`GET /api/orders` & `GET /api/users/{userId}/orders`)**:
`userId`, `status`, `minTotalAmount`, `maxTotalAmount`, `createdAfter` (ISO-8601), `createdBefore` (ISO-8601), `page`, `size`, `sort`

**Example — Place Order (`POST /api/orders`)**:
```json
{
  "userId": 1,
  "items": [
    {
      "productId": 1,
      "quantity": 2
    },
    {
      "productId": 3,
      "quantity": 1
    }
  ]
}
```

---

### Actuator Endpoints

- `GET /actuator/health` — Application & database health status
- `GET /actuator/info` — Application info
- `GET /actuator/metrics` — JVM and HTTP metrics

---

## Error Responses

All validation and runtime errors return a standardized `ErrorResponse` payload:

```json
{
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed for one or more fields",
  "path": "/api/users",
  "timestamp": "2026-12-06T00:05:12.345",
  "validationErrors": {
    "email": "Invalid email format",
    "name": "Name is required"
  }
}
```

| HTTP Status | Trigger |
| :--- | :--- |
| `400 Bad Request` | Bean validation failure, malformed JSON, invalid parameter types, invalid category/tag IDs, or exceeding `app.order.max-items-per-order` |
| `404 Not Found` | User, Product, or Order ID does not exist |
| `409 Conflict` | Duplicate email, insufficient stock, cancelling an already cancelled order, or optimistic locking (`@Version`) conflict |
| `500 Internal Server Error` | Unhandled server error |
