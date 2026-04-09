# Database and Configuration

This page describes the database setup and configuration used in the project.


## Overview

The Restaurant Management Application uses a relational database to store persistent application data.

The main database solution in the project is:

- **MySQL**

The backend connects to the database through Spring Boot configuration, and the database stores application data such as users, organizations, checklists, tasks, documents, and reports.

```mermaid
erDiagram
    ORGANIZATION ||--o{ USER : has
    ORGANIZATION ||--o{ JOIN_REQUEST : receives
    ORGANIZATION ||--o{ CHECKLIST : owns
    ORGANIZATION ||--o{ DOCUMENT : stores
    ORGANIZATION ||--o{ DEVIATION_REPORT : contains

    USER }o--o{ ROLE : assigned
    USER ||--o{ JOIN_REQUEST : creates
    USER ||--o{ DOCUMENT : uploads
    USER ||--o{ DEVIATION_REPORT : reports
    USER ||--o{ TEMPERATURE_MEASUREMENT : records

    CHECKLIST }o--o{ TASK_TEMPLATE : uses
    CHECKLIST ||--o{ ACTIVATED_TASK : generates

    TASK_TEMPLATE ||--o{ ACTIVATED_TASK : becomes
    TEMPERATURE_ZONE ||--o{ TASK_TEMPLATE : linked_to

    ACTIVATED_TASK ||--o{ TEMPERATURE_MEASUREMENT : has

```



## Database Purpose

The database is used to store data that must persist between sessions and across users.

Examples include:

- User accounts  
- Organizations  
- Roles  
- Join requests  
- Checklists  
- Task templates  
- Activated tasks  
- Temperature measurements  
- Temperature zones  
- Documents  
- Deviation reports  

This enables the system to support multi-user and multi-organization workflows in a consistent way.


## Database Technology

The backend uses:

- **Spring Data JPA** for persistence  
- **MySQL** as the primary database  
- **H2** for development and testing scenarios  

This setup simplifies working with relational data while supporting both development and automated testing.


## Backend Configuration

The backend reads database configuration from environment variables.

### Key variables

```
DB_URL
DB_USERNAME
DB_PASSWORD
DB_DIALECT
```
Concrete values for local development are provided in the project setup instructions.

---

## Environment Configuration

In addition to database settings, the backend requires application-level configuration such as:

```
JWT_SECRET
COOKIE_SECURE
```

These values are also defined in the setup instructions.

---

## Docker-Based Local Setup

The project includes a **Docker Compose** setup for running the database locally.

- Defined in: `compose.yaml`  
- Allows quick startup without manual MySQL installation  

Exact commands and configuration values are described in the setup instructions.

---

## JPA and Schema Handling

The backend uses **Spring Data JPA** and **Hibernate** for persistence.

- The database schema is managed through application configuration during development  
- Entity changes in the backend are reflected automatically in the database  

This approach is efficient for development and testing. In production, more controlled migration tools can be used.

---

## Frontend Configuration

The frontend communicates with the backend using an API base URL.

### Environment variable

```
VITE_API_BASE_URL
```

This defines where API requests are sent.

The exact value for local development is provided in the setup instructions.

---

## Summary

The project uses:

- **MySQL** as the main database  
- **Spring Data JPA** for persistence  

Database access and application behavior are configured through environment variables. Local setup is simplified using Docker, while detailed configuration values are provided in the project setup instructions.

