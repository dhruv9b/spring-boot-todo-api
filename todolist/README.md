# Spring Boot Todo REST API

A clean, production-ready REST API for managing tasks, built with Spring Boot following clean architecture principles and best practices.

## 📋 Project Description

This is a comprehensive Todo management system that provides RESTful endpoints for creating, reading, updating, and deleting tasks. The project demonstrates clean architecture patterns, proper exception handling, input validation, and follows industry best practices for Spring Boot applications.

## 🛠 Tech Stack

- **Java 17** - Programming language
- **Spring Boot 3.5.4** - Application framework
- **Spring Data JPA** - Data persistence
- **Spring Web** - REST API framework
- **Spring Validation** - Input validation
- **MySQL** - Database (configurable)
- **Maven** - Build tool
- **Jakarta Persistence** - ORM annotations

## 📁 Folder Structure

```
src/main/java/com/example/todolist/
├── controller/          # REST API controllers
│   └── TaskController.java
├── service/            # Business logic layer
│   └── TaskService.java
├── repository/         # Data access layer
│   └── TaskRepository.java
├── dto/               # Data Transfer Objects
│   ├── TaskRequest.java
│   └── TaskResponse.java
├── exception/         # Custom exceptions and error handling
│   ├── TaskNotFoundException.java
│   ├── GlobalExceptionHandler.java
│   └── ErrorResponse.java
├── entity/            # JPA entities
│   └── Task.java
└── TodolistApplication.java  # Main application class
```

## 🚀 API Endpoints

### Base URL
```
http://localhost:8080/api/tasks
```

### Endpoints

| Method | Endpoint | Description | Authentication |
|--------|----------|-------------|----------------|
| `POST` | `/api/tasks` | Create a new task | No |
| `GET` | `/api/tasks` | Get all tasks | No |
| `GET` | `/api/tasks/{id}` | Get task by ID | No |
| `PUT` | `/api/tasks/{id}` | Update a task | No |
| `DELETE` | `/api/tasks/{id}` | Delete a task | No |
| `PUT` | `/api/tasks/{id}/complete` | Mark task as completed | No |

## 📝 Sample Request/Response

### Create Task
**Request:**
```bash
POST /api/tasks
Content-Type: application/json

{
  "title": "Complete project documentation",
  "description": "Write comprehensive README and API documentation",
  "dueDate": "25-12-2024"
}
```

**Response:**
```json
{
  "id": 1,
  "title": "Complete project documentation",
  "description": "Write comprehensive README and API documentation",
  "completed": false,
  "dueDate": "25-12-2024",
  "createdAt": "24:02:2026:20:36:45"
}
```

### Get All Tasks
**Response:**
```json
[
  {
    "id": 1,
    "title": "Complete project documentation",
    "description": "Write comprehensive README and API documentation",
    "completed": false,
    "dueDate": "25-12-2024",
    "createdAt": "24:02:2026:20:36:45"
  },
  {
    "id": 2,
    "title": "Review code changes",
    "description": "Review pull requests and provide feedback",
    "completed": true,
    "dueDate": "20-12-2024",
    "createdAt": "24:02:2026:19:30:22"
  }
]
```

### Update Task
**Request:**
```bash
PUT /api/tasks/1
Content-Type: application/json

{
  "title": "Complete project documentation (Updated)",
  "description": "Write comprehensive README and API documentation with examples",
  "completed": true,
  "dueDate": "26-12-2024"
}
```

**Response:**
```json
{
  "id": 1,
  "title": "Complete project documentation (Updated)",
  "description": "Write comprehensive README and API documentation with examples",
  "completed": true,
  "dueDate": "26-12-2024",
  "createdAt": "24:02:2026:20:36:45"
}
```

### Error Response
**Response (404 Not Found):**
```json
{
  "timestamp": "24-02-2026 20:36:45",
  "status": 404,
  "error": "Task Not Found",
  "message": "Task not found with id: 999",
  "path": "/api/tasks/999"
}
```

### Validation Error Response
**Response (400 Bad Request):**
```json
{
  "timestamp": "24-02-2026 20:36:45",
  "status": 400,
  "error": "Validation Failed",
  "message": "{title=Title is required}",
  "path": "/api/tasks"
}
```

## 🏃‍♂️ How to Run Locally

### Prerequisites
- Java 17 or higher
- Maven 3.6 or higher
- MySQL 8.0 or higher (or H2 for testing)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd todolist
   ```

2. **Configure Database**
   
   Update `src/main/resources/application.properties`:
   ```properties
   # MySQL Configuration
   spring.datasource.url=jdbc:mysql://localhost:3306/todo_db
   spring.datasource.username=your_username
   spring.datasource.password=your_password
   spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
   
   # JPA Configuration
   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=true
   spring.jpa.properties.hibernate.format_sql=true
   spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
   ```

   For development with H2 (in-memory database):
   ```properties
   spring.datasource.url=jdbc:h2:mem:testdb
   spring.datasource.driverClassName=org.h2.Driver
   spring.datasource.username=sa
   spring.datasource.password=
   spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
   spring.h2.console.enabled=true
   ```

3. **Create Database (MySQL only)**
   ```sql
   CREATE DATABASE todo_db;
   ```

4. **Run the Application**
   ```bash
   # Using Maven wrapper
   ./mvnw spring-boot:run
   
   # Or using Maven
   mvn spring-boot:run
   ```

5. **Access the Application**
   - API Base URL: http://localhost:8080/api/tasks
   - H2 Console (if using H2): http://localhost:8080/h2-console

### Testing the API

You can use tools like Postman, curl, or any HTTP client to test the endpoints:

```bash
# Create a task
curl -X POST http://localhost:8080/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Sample Task","description":"This is a test task","dueDate":"25-12-2024"}'

# Get all tasks
curl http://localhost:8080/api/tasks

# Get a specific task
curl http://localhost:8080/api/tasks/1

# Update a task
curl -X PUT http://localhost:8080/api/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{"title":"Updated Task","description":"Updated description","completed":true,"dueDate":"26-12-2024"}'

# Mark task as completed
curl -X PUT http://localhost:8080/api/tasks/1/complete

# Delete a task
curl -X DELETE http://localhost:8080/api/tasks/1
```

## 🔧 Development

### Build and Test
```bash
# Clean and compile
./mvnw clean compile

# Run tests
./mvnw test

# Package the application
./mvnw package

# Run with specific profile
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

### Project Features
- ✅ Clean Architecture with proper package separation
- ✅ Constructor dependency injection
- ✅ DTO pattern for API contracts
- ✅ Comprehensive exception handling
- ✅ Input validation with Jakarta Validation
- ✅ RESTful API design
- ✅ Transaction management
- ✅ Production-ready error responses

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

**Note**: This API follows clean architecture principles and Spring Boot best practices, making it suitable for production use and further development.
