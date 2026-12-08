# Tutor Application System

A full-stack web application for managing tutor applications, academic qualifications, professional experience and document verification. The system brings applicants, education managers and administrators together in a role-based workflow for reviewing and approving tutor applications.

## Features

- User registration and login using JWT authentication and BCrypt password hashing.
- Role-based access control using Spring Security and protected React routes.
- Tutor profile creation and management.
- Academic qualification and professional experience management APIs.
- Supporting document records with URLs, file metadata and verification status.
- Application creation, submission, approval, rejection and resubmission.
- Dedicated dashboards for tutors, education managers and administrators.
- REST APIs with DTO-based request/response handling, input validation and centralized exception handling.
- MySQL persistence with Spring Data JPA and Hibernate.
- Swagger/OpenAPI documentation for exploring backend endpoints.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, Vite, Tailwind CSS, React Router, Axios, React Icons |
| Backend | Java 21, Spring Boot, Spring MVC, Spring Security |
| Database | MySQL, Spring Data JPA, Hibernate |
| Authentication | JWT (JJWT), BCrypt |
| API documentation | Springdoc OpenAPI, Swagger UI |
| Build tools | Maven Wrapper, npm |

## User Roles

| Role | Purpose |
| --- | --- |
| `GUEST` | Initial applicant role; access to profile creation |
| `TUTOR` | Manage tutor information, qualifications, documents and applications |
| `EDUCATION_MANAGER` | Review applications, verify qualifications and documents, approve or reject applications |
| `ADMIN` | Administrative management of users, tutors and application records |

## Application Workflow

```mermaid
flowchart TD
    A[Register and sign in] --> B[Create tutor profile]
    B --> C[Add qualifications and supporting documents]
    C --> D[Create draft application]
    D --> E[Submit application]
    E --> F[Manager or admin reviews application]
    F --> G{Decision}
    G -->|Approve| H[Approved]
    G -->|Reject with reason| I[Rejected]
    I --> J[Update and resubmit]
    J --> F
```

The backend defines `DRAFT`, `SUBMITTED`, `UNDER_REVIEW`, `APPROVED`, `REJECTED` and `RESUBMITTED` statuses. The implemented submission and decision endpoints support the main workflow shown above; `UNDER_REVIEW` is defined in the enum but a separate transition endpoint is not documented here.

## Architecture

```mermaid
flowchart LR
    A[React frontend] -->|Axios / JSON / Bearer JWT| B[Spring Security]
    B --> C[REST controllers]
    C --> D[Service layer]
    D --> E[Spring Data JPA repositories]
    E --> F[(MySQL)]
    D --> G[DTOs and mappers]
```

The application separates HTTP request handling, business logic, persistence and data transfer objects. Spring Security authenticates requests using JWTs and controller-level role restrictions. React Router provides role-specific navigation and protected pages.

## Project Structure

```text
Tutor_Application_System/
├── backend/
│   ├── pom.xml
│   ├── mvnw
│   ├── mvnw.cmd
│   └── src/
│       ├── main/java/com/example/Tutor_Application_System/
│       │   ├── config/
│       │   ├── controller/
│       │   ├── dto/
│       │   ├── enums/
│       │   ├── exception/
│       │   ├── mapper/
│       │   ├── models/
│       │   ├── repository/
│       │   ├── security/
│       │   └── service/
│       └── test/
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   │   ├── admin/
│   │   │   ├── auth/
│   │   │   ├── educationmanager/
│   │   │   ├── home/
│   │   │   └── user/
│   │   └── main.jsx
│   └── package.json
└── LICENSE
```

## Getting Started

### Prerequisites

- Java Development Kit (JDK) 21
- Node.js 22.12+ (or a newer version supported by the installed Vite release) and npm
- MySQL Server
- Git

### 1. Clone the repository

```bash
git clone https://github.com/vidhunkrishna/Tutor_Application_System.git
cd Tutor_Application_System
```

### 2. Configure MySQL and Spring Boot

Create a local development database:

```sql
CREATE DATABASE tutor_application_system;
```

Create `backend/src/main/resources/application.properties`. This file is intentionally excluded from Git. The following is a suggested local configuration; replace the placeholders with your own development credentials.

```properties
spring.application.name=Tutor_Application_System
server.port=8080
spring.datasource.url=jdbc:mysql://localhost:3306/tutor_application_system
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=update
jwt.secret=${JWT_SECRET}
jwt.expiration=3600000
```

Set the environment variables in your terminal or IDE before starting the application. On Windows PowerShell, for example:

```powershell
$env:DB_USERNAME = "your_mysql_username"
$env:DB_PASSWORD = "your_mysql_password"
$env:JWT_SECRET = node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

The JWT secret must have at least 32 bytes for HS256. The expiration is in milliseconds. Use `ddl-auto=update` only for local development and never commit credentials.

### 3. Start the backend

From the repository root:

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

On Linux or macOS, use `./mvnw spring-boot:run` instead.

Backend: http://localhost:8080

### 4. Start the frontend

In a separate terminal, from the repository root:

```bash
cd frontend
npm ci
npm run dev
```

Frontend: http://localhost:5173

The current frontend calls the backend at `http://localhost:8080`, and the backend CORS configuration allows `http://localhost:5173`. Keep these addresses for local development or update both configurations consistently.

## API Documentation

Swagger UI: http://localhost:8080/swagger-ui/index.html  
OpenAPI JSON: http://localhost:8080/v3/api-docs

Use a JWT in the `Authorization: Bearer <token>` header for protected endpoints.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/auth/register` | Register a user |
| POST | `/auth/login` | Authenticate and obtain JWT |
| GET / POST | `/tutors` | List or create tutor profiles |
| GET | `/tutors/user/{userId}` | Retrieve a tutor by user ID |
| GET / POST | `/qualifications` | List or create qualifications |
| PUT | `/qualifications/{id}/verify` | Verify a qualification |
| GET / POST | `/experiences` | List or create experience records |
| GET / POST | `/documents` | List or create document records |
| PUT | `/documents/{id}/verify` | Verify a document |
| GET / POST | `/applications` | List or create applications |
| GET | `/applications/tutor/{tutorId}` | Retrieve the latest tutor application |
| GET | `/applications/status/{status}` | Filter applications by status |
| PUT | `/applications/{id}/submit` | Submit or resubmit an application |
| PUT | `/applications/{id}/approve` | Approve an application |
| PUT | `/applications/{id}/reject?reason=...` | Reject with a reason |
| GET | `/user` | List users (admin) |

Additional record-specific read, update and delete endpoints are defined in the controllers. Permissions vary by endpoint; use Swagger and the controller annotations for details.

## Verification and Development Status

```bash
# Frontend (run inside frontend/)
npm run lint
npm run build
```

```powershell
# Backend (run inside backend/)
.\mvnw.cmd test
```

The repository includes a Spring Boot test class. A successful end-to-end build or test run has not been established by this documentation review.

This project is intended for local development. Document submission currently stores external URLs and file metadata rather than implementing binary file storage. Before production deployment, strengthen record-level ownership checks, enforce valid application status transitions, review privileged account provisioning, configure production CORS and externalize frontend API URLs. Use synthetic applicant and document data during testing.

## Author

**Vidhun Krishna S**

- [GitHub](https://github.com/vidhunkrishna)
- [Portfolio](https://vidhunkrishnas-portfolio.vercel.app)

## License

See the [LICENSE](LICENSE) file for license terms.
