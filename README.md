# Generated API (Java / Spring Boot)

## Project Structure

```
src/main/java/com/example/generated/
├── GeneratedApiApplication.java    # Entry point
├── config/                         # Configuration classes
│   ├── CorsConfig.java
│   └── RateLimitFilter.java
├── exception/                      # Error handling
│   ├── GlobalExceptionHandler.java
│   └── ResourceNotFoundException.java
├── model/                          # JPA entity classes
│   └── {Entity}.java
├── repository/                     # Data access layer
│   └── {Entity}Repository.java
├── service/                        # Business logic layer
│   └── {Entity}Service.java
└── controller/                     # REST endpoints
    └── {Entity}Controller.java
```

## How to run

**From your IDE** — Run `GeneratedApiApplication` (main method).

**From terminal**
```bash
mvn spring-boot:run
# With H2 in-memory:
mvn spring-boot:run -Dspring-boot.run.profiles=h2
```

**Build JAR:** `mvn package` then `java -jar target/*.jar`

The API starts on **http://localhost:8080**.

## Authentication (JWT)

This API uses **JWT (JSON Web Token)** authentication. All endpoints except `/api/auth/**` require a valid token.

### Configuration

Set these in `application.properties`:

```properties
jwt.secret=changeme-replace-with-a-long-random-secret-key-at-least-32-chars
jwt.expiration=86400000   # Token expiry in milliseconds (default: 24 hours)
```

### Register a new user

```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username": "testuser", "password": "secret123", "email": "test@example.com"}'
```

Response: `{"token": "eyJhbGci...", "message": "User registered successfully"}`

### Login

```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "testuser", "password": "secret123"}'
```

Response: `{"token": "eyJhbGci..."}`

### Use the token on protected routes

```bash
curl http://localhost:8080/api/{endpoint} \
  -H "Authorization: Bearer <your-token-here>"
```

Without a valid token you will receive a **401 Unauthorized** response.

## Endpoints

### Customer

| Method | URL | Description |
|--------|-----|-------------|
| GET    | `/api/customers` | List all (supports `?page=&size=&sort=`) |
| POST   | `/api/customers` | Create one |
| GET    | `/api/customers/{id}` | Get by ID |
| PUT    | `/api/customers/{id}` | Update by ID |
| DELETE | `/api/customers/{id}` | Delete by ID |
| GET    | `/api/customers/search?q=term` | Search across text fields |

#### `POST /api/customers` — Create Customer

**Request body:**
```json
{
  "name": "John Doe",
  "email": "user@example.com"
}
```

**Response (201):**
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "user@example.com"
}
```

#### `GET /api/customers` — List Customers

**Response (200):**
```json
[
  {
    "id": 1,
    "name": "John Doe",
    "email": "user@example.com"
  }
]
```

#### `GET /api/customers/{id}` — Get Customer by ID

**Response (200):**
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "user@example.com"
}
```

#### `PUT /api/customers/{id}` — Update Customer

**Request body:**
```json
{
  "name": "John Doe",
  "email": "user@example.com"
}
```

**Response (200):**
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "user@example.com"
}
```

#### `DELETE /api/customers/{id}` — Delete Customer

**Response:** `204 No Content`

