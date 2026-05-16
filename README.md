# Employee Management System

A full-stack web application for managing employee records, built with **Spring Boot** and the **Model–View–Controller (MVC)** pattern. The UI uses **Thymeleaf** and **Bootstrap 5**, with **MySQL** as the persistent store.

---

## Features

- **Add employee** — create records with server-side validation
- **View employee list** — responsive table with formatted salary
- **Edit employee** — update existing records
- **Delete employee** — remove records with a confirmation prompt
- **Flash messages** — success and error feedback after actions

---

## Tech Stack

| Layer        | Technology                          |
|-------------|--------------------------------------|
| Backend     | Spring Boot 3.2, Spring MVC, Spring Data JPA |
| View        | Thymeleaf 3                         |
| Frontend    | Bootstrap 5 (CDN)                   |
| Database    | MySQL 8+                            |
| Validation  | Jakarta Bean Validation               |
| Build       | Maven                               |
| Language    | Java 17                             |

---

## Architecture

The application follows a classic layered MVC design:

```
Browser  →  Controller  →  Service  →  Repository  →  MySQL
                ↓
           Thymeleaf templates (View)
```

| Package / folder        | Responsibility                                      |
|-------------------------|-----------------------------------------------------|
| `controller`            | HTTP routing, form handling, redirects              |
| `service`               | Business logic and transaction boundaries           |
| `repository`            | Data access via Spring Data JPA                     |
| `entity`                | JPA entity mapped to the `employees` table          |
| `templates/`            | Thymeleaf HTML views                                |
| `static/`               | Custom CSS                                          |

---

## Employee Model

| Field        | Type     | Notes                          |
|-------------|----------|--------------------------------|
| `id`        | Long     | Auto-generated primary key     |
| `fullName`  | String   | Required                       |
| `email`     | String   | Required, unique, valid email  |
| `department`| String   | Required                       |
| `role`      | String   | Required                       |
| `salary`    | Double   | Required, must be positive     |

---

## Prerequisites

- **JDK 17** or later
- **Maven 3.8+**
- **MySQL 8+** running locally (or reachable over the network)

---

## Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd ems
```

### 2. Configure the database

Create a MySQL database (optional — the app can create `ems_db` automatically if the user has permission):

```sql
CREATE DATABASE IF NOT EXISTS ems_db;
```

Update credentials in `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/ems_db?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
spring.datasource.username=your_username
spring.datasource.password=your_password
```

### 3. Build and run

```bash
mvn clean install
mvn spring-boot:run
```

Alternatively, run the main class from your IDE:

```
com.ems.EmsApplication
```

### 4. Open the application

Navigate to:

```
http://localhost:8080
```

You will be redirected to the employee list at `/employees`.

---

## HTTP Endpoints

| Method | Path                    | Description              |
|--------|-------------------------|--------------------------|
| GET    | `/`                     | Redirect to employee list |
| GET    | `/employees`            | List all employees       |
| GET    | `/employees/new`        | Show add form            |
| POST   | `/employees`            | Create employee          |
| GET    | `/employees/{id}/edit`  | Show edit form           |
| POST   | `/employees/{id}`       | Update employee          |
| POST   | `/employees/{id}/delete`| Delete employee        |

---

## Project Structure

```
ems/
├── pom.xml
├── README.md
└── src/
    ├── main/
    │   ├── java/com/ems/
    │   │   ├── EmsApplication.java
    │   │   ├── controller/
    │   │   │   ├── EmployeeController.java
    │   │   │   └── HomeController.java
    │   │   ├── entity/
    │   │   │   └── Employee.java
    │   │   ├── repository/
    │   │   │   └── EmployeeRepository.java
    │   │   └── service/
    │   │       └── EmployeeService.java
    │   └── resources/
    │       ├── application.properties
    │       ├── static/css/style.css
    │       └── templates/
    │           ├── fragments/layout.html
    │           └── employees/
    │               ├── list.html
    │               └── form.html
    └── test/
```

---

## Configuration Reference

| Property                         | Default   | Description                    |
|----------------------------------|-----------|--------------------------------|
| `server.port`                    | `8080`    | HTTP port                      |
| `spring.jpa.hibernate.ddl-auto`  | `update`  | Auto-update schema on startup  |
| `spring.jpa.show-sql`            | `true`    | Log SQL in the console         |
| `spring.thymeleaf.cache`         | `false`   | Disable template cache (dev) |

For production, set `spring.jpa.hibernate.ddl-auto` to `validate` or `none`, enable Thymeleaf caching, and use environment variables or externalized config for database credentials.

---

## Development Tips

- **Hot reload templates** — `spring.thymeleaf.cache=false` is enabled for development.
- **Schema changes** — Hibernate updates the schema automatically with `ddl-auto=update`. For controlled migrations, consider Flyway or Liquibase.
- **Unique email constraint** — duplicate emails on create/update will result in a database error; extend the service layer to return a user-friendly message if needed.

---

## License

This project is provided as-is for educational and demonstration purposes. Add a license file if you plan to distribute or open-source the codebase.
