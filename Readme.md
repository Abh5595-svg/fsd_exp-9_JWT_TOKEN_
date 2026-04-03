# 🔐 JWT Authentication Demo — Spring Boot + Spring Security + MySQL

> A full-stack secure REST API built with **Spring Boot 3.3.5**, implementing **JWT (JSON Web Token)** based stateless authentication and authorization using **Spring Security 6**, **JPA/Hibernate**, and **MySQL**.

---

## 📌 Project Overview

This project demonstrates how to implement a production-ready authentication system using JWT tokens in a Spring Boot application. Users can register and log in to receive a JWT token, which must be passed in the `Authorization` header to access protected API endpoints.

The project was built as part of **Experiment 9** of the Full Stack Development lab series at **Chandigarh University (CSE AI&ML, 6th Semester)**.

---

## 🛠️ Tech Stack

| Technology | Version |
|---|---|
| Java | 21 |
| Spring Boot | 3.3.5 |
| Spring Security | 6.3.4 |
| Hibernate / JPA | 6.5.3 |
| MySQL | 8.0.43 |
| JJWT (JWT Library) | 0.12.3 |
| Lombok | 1.18.34 |
| Maven | 3.x |
| IDE | IntelliJ IDEA 2025.3.3 |

---

## 📁 Project Structure

```
com.AIML2B.JWT_demo
│
├── config/
│   └── SecurityConfig.java          # Spring Security config, JWT filter registration
│
├── Controller/
│   ├── AuthController.java          # /register and /login endpoints
│   ├── HelloController.java         # Public root endpoint
│   └── StudentController.java       # Protected /api/students endpoints
│
├── Entity/
│   ├── UserEntity.java              # User table (id, name, email, password, role)
│   └── StudentEntity.java           # Student table (id, name, email, course)
│
├── filter/
│   └── JwtAuthFilter.java           # Intercepts requests and validates JWT
│
├── Repository/
│   ├── UserRepository.java          # JPA repo for users
│   └── StudentRepository.java       # JPA repo for students
│
├── Service/
│   ├── AuthService.java             # Register + Login business logic
│   ├── JwtService.java              # Token generation and validation
│   └── UserDetailsServiceImpl.java  # Loads user from DB for Spring Security
│
└── JwtDemoApplication.java          # Main entry point
```

---

## 🔑 Authentication Flow

```
Client                          Server
  |                               |
  |-- POST /register -----------> |
  |   { name, email, password }   |
  |                               |--> BCrypt encrypt password
  |                               |--> Save to MySQL (users table)
  |                               |--> Generate JWT token
  |<-- { token: "eyJhbG..." } --- |
  |                               |
  |-- POST /login --------------> |
  |   { email, password }         |
  |                               |--> Validate credentials
  |                               |--> Generate JWT token
  |<-- { token: "eyJhbG..." } --- |
  |                               |
  |-- GET /api/students/1 ------> |
  |   Authorization: Bearer token |
  |                               |--> JwtAuthFilter validates token
  |                               |--> Load user from DB
  |                               |--> Set SecurityContext
  |<-- { id, name, email, course} |
```

---

## 🔓 Public Endpoints

| Method | URL | Description |
|---|---|---|
| GET | `/` | Welcome message |
| POST | `/register` | Register new user, returns JWT |
| POST | `/login` | Login with credentials, returns JWT |

## 🔒 Protected Endpoints (Require Bearer Token)

| Method | URL | Description |
|---|---|---|
| POST | `/api/students` | Add a new student |
| GET | `/api/students/{id}` | Get student by ID |

---

## 📸 Screenshots

### Image 1 — Application Running in IntelliJ
![App Running](screenshots/image1.png)

The Spring Boot application successfully started in IntelliJ IDEA. The Run tab shows the embedded **Apache Tomcat server initialized on port 8080**, HikariCP connection pool connected to MySQL, and Hibernate automatically creating the `students` and `users` tables in the `jwt_demo_db` database.

---

### Image 2 — Project Structure in IntelliJ
![Project Structure](screenshots/image2.png)

The complete project structure showing all packages: `config`, `Controller`, `Entity`, `filter`, `Repository`, `Service`, and the main `JwtDemoApplication` entry point — all organized under the `com.AIML2B.JWT_demo` base package.

---

### Image 3 — POST /register (Postman)
![Register](screenshots/image3.png)

Testing the **register endpoint** in Postman. A `POST` request is sent to `http://localhost:8080/register` with the body:
```json
{
  "name": "Abhinav",
  "email": "abhinav@test.com",
  "password": "1234"
}
```
**Response: 200 OK** — The server returns a JWT token. The password is BCrypt-encrypted before being stored in MySQL.

---

### Image 4 — POST /login (Postman)
![Login](screenshots/image4.png)

Testing the **login endpoint** in Postman. A `POST` request to `http://localhost:8080/login` with email and password credentials. **Response: 200 OK** — A new JWT token is returned. This token must be used as a Bearer token for all protected routes.

---

### Image 5 — GET /api/students/1 (Protected Route)
![Get Student](screenshots/image5.png)

Testing a **protected GET endpoint** with Bearer token authorization. The request to `http://localhost:8080/api/students/1` includes the JWT token in the `Authorization` header. **Response: 200 OK** — Returns the student data:
```json
{
  "id": 1,
  "name": "Abhinav",
  "email": "abhinav@cu.com",
  "course": "CSE AI&ML"
}
```
Without the token, this endpoint returns **403 Forbidden**.

---

### Image 6 — POST /api/students (Protected Route)
![Add Student](screenshots/image6.png)

Testing the **protected POST endpoint** to add a new student. The request includes the Bearer token and a JSON body with student details. **Response: 200 OK** — The student is saved to the MySQL `students` table and returned with an auto-generated `id: 2`.

---

## ⚙️ Setup & Run

### Prerequisites
- Java 21+
- MySQL 8.x running locally
- Maven 3.x
- IntelliJ IDEA (recommended)

### Steps

**1. Clone the repository**
```bash
git clone https://github.com/Abh5595-svg/JWT_demo.git
cd JWT_demo
```

**2. Create MySQL database**
```sql
CREATE DATABASE jwt_demo_db;
```

**3. Update `application.properties`**
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/jwt_demo_db
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD

jwt.secret=404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970
jwt.expiration=86400000
```

**4. Run the app**
```bash
mvn spring-boot:run
```
Or run `JwtDemoApplication.java` directly from IntelliJ.

---

## 🧪 Testing with Postman

**Register:**
```
POST http://localhost:8080/register
Body: { "name": "Abhinav", "email": "abhinav@test.com", "password": "1234" }
```

**Login:**
```
POST http://localhost:8080/login
Body: { "email": "abhinav@test.com", "password": "1234" }
```

**Add Student (copy token from login response):**
```
POST http://localhost:8080/api/students
Authorization: Bearer <your_token>
Body: { "name": "Abhinav", "email": "abhinav@cu.com", "course": "CSE AI&ML" }
```

**Get Student:**
```
GET http://localhost:8080/api/students/1
Authorization: Bearer <your_token>
```

---

## 🔐 Security Configuration

- **CSRF**: Disabled (stateless REST API)
- **Session Management**: `STATELESS` — no server-side sessions
- **Password Encoding**: BCrypt
- **JWT Filter**: `JwtAuthFilter` runs before `UsernamePasswordAuthenticationFilter` on every request
- **Public routes**: `/`, `/register`, `/login`
- **All other routes**: Require valid JWT token

---

## ✅ Conclusion

This experiment successfully demonstrated the implementation of **JWT-based stateless authentication** in a Spring Boot REST API. Key concepts covered:

- Secure user registration with **BCrypt password hashing**
- **JWT token generation** using HMAC-SHA256 signing
- **Stateless session management** using Spring Security
- Custom **JWT filter** for request interception and token validation
- **Role-based access control** with protected API endpoints
- **MySQL integration** via Spring Data JPA and Hibernate auto-DDL

The API was fully tested using Postman, confirming that protected endpoints return `403 Forbidden` without a valid token and `200 OK` with one.

---

## 👨‍💻 Author

**Abhinav**
B.E. (Hons.) CSE — AI & ML Specialization
Chandigarh University | 6th Semester
GitHub: [@Abh5595-svg](https://github.com/Abh5595-svg)