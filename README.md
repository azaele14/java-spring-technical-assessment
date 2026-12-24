Java Spring Technical Assessment
Sales management system built with Java 17 and Spring Boot 4.0.3 that implements RESTful APIs for managing products, stores, and sales with JWT authentication and PostgreSQL database.

✨ Key Features
Complete CRUD operations for Products, Stores, and Sales
JWT Authentication with Spring Security
PostgreSQL database with Flyway migrations
Interactive API documentation with Swagger/OpenAPI 3
Dockerized database setup
Layered architecture following best practices
🛠 Tech Stack
Backend: Java 17 • Spring Boot 4.0.3 • Spring Data JPA • Spring Security • Maven

Database: PostgreSQL 16 • Flyway • Hibernate

Security: JWT (jjwt 0.12.6) • BCrypt

Documentation: SpringDoc OpenAPI 2.7.0 • Swagger UI

Tools: Lombok • Docker Compose

🏗 Project Structure
src/main/java/com/ventadirecta/pruebatecnica/
├── controller/        # REST API endpoints (Auth, Products, Stores, Sales)
├── service/          # Business logic layer
├── repository/       # Data access layer (JPA)
├── model/           # JPA entities (Product, Store, Sale, SaleDetail)
├── dto/             # Data Transfer Objects
├── security/        # JWT authentication & Spring Security config
├── config/          # Application configuration
├── mapper/          # Entity ↔ DTO mapping
├── exceptions/      # Custom exception handling
└── util/            # Utility classes
📊 Database Schema
Store → Has many Sales → Each has many SaleDetails → Each references a Product

Store: id, name, address
Product: id, name, category, price, quantity
Sale: id, date, status, total, store_id (FK)
SaleDetail: id, sale_id (FK), product_id (FK), quantity, price
🚀 Quick Start
Prerequisites
Java JDK 17+
Docker & Docker Compose
Maven 3.6+ (or use included mvnw)
Installation
# 1. Clone the repository
git clone <repository-url>
cd java-spring-technical-assessment

# 2. Start PostgreSQL with Docker
cp .env.example .env   # then change the values
docker-compose up -d

# 3. Build and run the application
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
The application will start at http://localhost:8080

Database Connection:

Host: localhost:5432
Database: pruebatecnica
User and password: see "Credentials" below
Flyway migrations will run automatically on startup.

🔌 API Endpoints
Authentication
POST /api/v1/auth/login    # Get JWT token (public)
Products, Stores & Sales
All endpoints require JWT authentication via Authorization: Bearer <token> header.

Resource	Endpoints
Products	GET/POST /api/v1/products
GET/PUT/DELETE /api/v1/products/{id}
Stores	GET/POST /api/v1/stores
GET/PUT/DELETE /api/v1/stores/{id}
Sales	GET/POST /api/v1/sales
GET/PUT/DELETE /api/v1/sales/{id}
How to Authenticate
Login to get a token:

curl -X POST http://localhost:8080/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "admin123"}'
Use the token in subsequent requests:

curl -H "Authorization: Bearer <your-token>" \
  http://localhost:8080/api/v1/products
📚 Swagger Documentation
Swagger UI: http://localhost:8080/swagger-ui.html

OpenAPI JSON: http://localhost:8080/v3/api-docs

To test protected endpoints in Swagger:

Use /api/v1/auth/login to get a token
Click "Authorize" button and enter: Bearer <your-token>
Test any endpoint
🐳 Docker Commands
docker-compose up -d           # Start PostgreSQL
docker-compose down            # Stop container
docker-compose logs -f         # View logs
docker-compose down -v         # Stop and remove data (⚠️)
Connect to database:

docker exec -it pruebatecnica-database psql -U app_user -d pruebatecnica
🧪 Design Patterns & Best Practices
Layered Architecture: Controller → Service → Repository
DTO Pattern: Entity/DTO separation
JWT Security: Stateless authentication with BCrypt
Flyway Migrations: Versioned database changes
API Versioning: /api/v1/... endpoints
Exception Handling: Centralized error responses
Swagger Documentation: Interactive API docs
🔧 Configuration
Key settings in application.properties:

# Database
spring.datasource.url=jdbc:postgresql://localhost:5432/pruebatecnica
spring.datasource.username={cipher}...
spring.datasource.password={cipher}...

# JWT (token valid for 24 hours)
jwt.secret={cipher}...
jwt.expiration=86400000

# Server
server.port=8080
⚠️ Production: Use environment variables for sensitive data.

## Credentials

The database credentials and the JWT key are encrypted with Spring Cloud `{cipher}` in `application.properties`. The `ENCRYPT_KEY` is not in the repository.

**Without the key (`dev` profile):** copy `.env.example` to `.env`, change the values and run with `-Dspring-boot.run.profiles=dev`.

**With the key:** put the key and the same credentials that are encrypted in `.env`, and run without a profile.

**To encrypt a new value:**

```bash
export ENCRYPT_KEY=your-key
./mvnw -q test-compile org.codehaus.mojo:exec-maven-plugin:3.5.0:java \
  -Dexec.classpathScope=test \
  -Dexec.mainClass=com.ventadirecta.pruebatecnica.herramientas.CifrarValor \
  -Dexec.args="value-to-encrypt"
```

PostgreSQL only reads the user and password when it first creates the database. If you already had the container, remove it with `docker-compose down -v`. This deletes the local data, and Flyway creates the tables again.

📝 Additional Info
HTTP Status Codes:

2xx - Success
400 - Invalid data
401 - Missing/invalid token
404 - Resource not found
Running Tests:

./mvnw test
Hot Reload (Development): Add spring-boot-devtools to pom.xml

Developed with ❤️ using Java 17 and Spring Boot 4.0.3
