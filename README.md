# Employee Management System

A full-stack Employee Management web application developed with a **Spring Boot** REST API backend, **MySQL** database, and a lightweight, modular **Vanilla JavaScript / HTML5 / CSS3** frontend.

---

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Database Setup](#-database-setup)
- [Getting Started](#-getting-started)
  - [1. Backend Setup](#1-backend-setup)
  - [2. Frontend Setup](#2-frontend-setup)
- [API Endpoints](#-api-endpoints)
  - [Employee Endpoints](#employee-endpoints)
  - [Manager Endpoints](#manager-endpoints)
- [Configuration & Environment Variables](#-configuration--environment-variables)
- [Future Improvements](#-future-improvements)

---

## ✨ Features

- **Employee Management (CRUD)**:
  - View all employees in a structured table.
  - Add new employees with name, email, and job role validation.
  - Update existing employee details inline.
  - Delete employees with instant UI updates.
  - Search employees by ID or by name.
- **Manager Management**:
  - API support for manager registration, retrieval, updating, and removal.
- **Modular Frontend Architecture**:
  - Pure ES modules with centralized configuration (`config.js`).
  - Clean separation of HTML, CSS, and JavaScript.
- **Robust Backend**:
  - Spring Data JPA with automatic table schema generation/updating (`ddl-auto=update`).
  - Bean Validation (`@Valid`, `@NotBlank`, `@Email`).
  - Centralized global exception handling (`@ControllerAdvice`) returning proper HTTP status codes (e.g., `404 Not Found`).
  - Configurable CORS policy to easily connect frontends from different hosts or ports.

---

## 🛠 Tech Stack

### Backend
- **Language**: Java 17
- **Framework**: Spring Boot (Spring MVC, Spring Data JPA)
- **Database**: MySQL
- **Validation**: Jakarta Bean Validation
- **Build Tool**: Maven / Maven Wrapper (`mvnw`)

### Frontend
- **Markup & Styling**: HTML5, CSS3
- **Scripting**: Modern Vanilla JavaScript (ES6+ Modules, Fetch API)
- **Recommended Server**: VS Code Live Server (Port `5500`) or any static web server

---

## 📂 Project Structure

```text
employee-management/
├── backend/
│   ├── mvnw / mvnw.cmd                     # Maven wrapper scripts
│   ├── pom.xml                             # Maven build dependencies & configuration
│   └── src/
│       ├── main/
│       │   ├── java/com/example/employee_management/
│       │   │   ├── EmployeeManagementApplication.java  # Main Spring Boot entry point
│       │   │   ├── configuration/                      # Security & CORS configuration
│       │   │   ├── controller/                         # REST controllers (Employee, Manager)
│       │   │   ├── dto/                                # Data transfer objects
│       │   │   ├── exception/                          # Custom exceptions & global handler
│       │   │   ├── model/                              # JPA Entities (Employee, Manager)
│       │   │   ├── repository/                         # Spring Data JPA repositories
│       │   │   └── service/                            # Business logic services
│       │   └── resources/
│       │       └── application.properties              # Port, DB connection & CORS settings
│       └── test/                                       # Unit and integration tests
├── frontend/
│   ├── html/
│   │   ├── employees.html                  # Employees list and update table
│   │   └── addEmployee.html                # Employee registration form
│   ├── css/
│   │   ├── employee.css                    # Styling for employees list
│   │   └── addEmployee.css                 # Styling for employee form
│   └── js/
│       ├── config.js                       # Centralized backend API URL config
│       ├── employee.js                     # Fetching, listing, updating, deleting logic
│       └── addEmployee.js                  # Form submission logic
└── README.md
```

---

## ⚙️ Prerequisites

Make sure the following tools are installed on your machine:
- **Java Development Kit (JDK)**: Version 17 or higher
- **MySQL Server**: Version 8.0+
- **Node.js / Live Server** (Optional, to serve static frontend files) or VS Code Live Server extension

---

## 🗄️ Database Setup

1. Open your MySQL terminal or MySQL Workbench:
   ```sql
   CREATE DATABASE employee_management;
   ```
2. By default, the application connects to MySQL with:
   - **Host**: `localhost:3306`
   - **Database**: `employee_management`
   - **User**: `root`
   - **Password**: *(empty by default, or set via environment variable)*

---

## 🚀 Getting Started

### 1. Backend Setup

1. Open a terminal and navigate to the backend directory:
   ```bash
   cd backend
   ```

2. (Optional) Provide your MySQL credentials if different from defaults:
   - On **Windows (PowerShell)**:
     ```powershell
     $env:DB_USERNAME="your_mysql_username"
     $env:DB_PASSWORD="your_mysql_password"
     ```
   - On **Linux / macOS**:
     ```bash
     export DB_USERNAME="your_mysql_username"
     export DB_PASSWORD="your_mysql_password"
     ```

3. Run the Spring Boot application using Maven:
   - **Windows**:
     ```powershell
     .\mvnw.cmd spring-boot:run
     ```
   - **Linux / macOS**:
     ```bash
     ./mvnw spring-boot:run
     ```

4. The backend server will start on: **`http://localhost:8081`**

---

### 2. Frontend Setup

Because the frontend uses modern ES6 modules (`import { API } from "./config.js"`), pages must be served via HTTP server (not directly opened with `file://`).

#### Option A: Using VS Code Live Server (Recommended)
1. Open the project in VS Code.
2. Right-click [`frontend/html/employees.html`](frontend/html/employees.html) or [`frontend/html/addEmployee.html`](frontend/html/addEmployee.html).
3. Select **"Open with Live Server"** (runs on port `5500` by default, matching CORS settings).

#### Option B: Using Python or Node static server
```bash
cd frontend
# Using Python:
python -m http.server 5500

# OR using Node npx:
npx serve -l 5500 .
```

Navigate to:
- **Employee Directory**: `http://localhost:5500/html/employees.html`
- **Add Employee**: `http://localhost:5500/html/addEmployee.html`

---

## 📡 API Endpoints

### Employee Endpoints

| Method | Endpoint | Description | Request Body |
|---|---|---|---|
| `GET` | `/employees` | Retrieve all employees | None |
| `GET` | `/employees/{id}` | Retrieve employee by ID | None |
| `GET` | `/employees/search?name={name}` | Search employees by name | None |
| `POST` | `/employees` | Register new employee | JSON (see below) |
| `PUT` | `/employees/{id}` | Update existing employee | JSON (see below) |
| `DELETE` | `/employees/{id}` | Delete an employee | None |

#### Sample Employee Payload (`POST` / `PUT`):
```json
{
  "name": "Alex Morgan",
  "email": "alex.morgan@example.com",
  "role": "Software Engineer"
}
```

---

### Manager Endpoints

| Method | Endpoint | Description | Request Body |
|---|---|---|---|
| `GET` | `/managers` | Retrieve all managers | None |
| `GET` | `/managers/{id}` | Retrieve manager by ID | None |
| `POST` | `/managers` | Add a new manager | JSON (see below) |
| `PUT` | `/managers/{id}` | Update manager details | JSON (see below) |
| `DELETE` | `/managers/{id}` | Delete a manager | None |

#### Sample Manager Payload (`POST` / `PUT`):
```json
{
  "name": "Jordan Lee",
  "email": "jordan.lee@example.com"
}
```

---

## 🔧 Configuration & Environment Variables

Key backend configurations are set in [`backend/src/main/resources/application.properties`](backend/src/main/resources/application.properties):

| Property | Default Value | Description |
|---|---|---|
| `server.port` | `8081` | Port on which the Spring Boot server runs |
| `spring.datasource.url` | `jdbc:mysql://localhost:3306/employee_management` | JDBC Connection URL |
| `spring.datasource.username` | `${DB_USERNAME:root}` | Database user |
| `spring.datasource.password` | `${DB_PASSWORD:}` | Database password |
| `cors.ip` | `${CORS_IP:localhost}` | Allowed CORS host address |
| `cors.allowed-origin` | `http://${cors.ip}:5500,http://localhost:5500` | Allowed origins for cross-origin requests |

----

## 🔮 Future Improvements

- Add employee-to-manager relational mapping (`@ManyToOne` / `@OneToMany`).
- Implement pagination, sorting, and advanced filtering.
- Unify frontend navigation into a single modern dashboard.
- Introduce user authentication and role-based access control (Spring Security + JWT).
