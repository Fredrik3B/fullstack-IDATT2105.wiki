# Project Structure

This page gives an overview of how the project is organized and where the main parts of the system are located.


## Overview

The project is split into two main applications:

- `frontend/restaurantapp-frontend` → client-side application  
- `backend` → server-side application  

In addition, the repository contains shared project-level files such as Docker Compose and documentation.


## Backend Structure

The backend is a **Spring Boot** application responsible for authentication, business logic, persistence, and API endpoints.

### Main Backend Packages

- **config**  
  Contains application configuration such as security, Swagger/OpenAPI, CORS, and startup configuration.

- **security**  
  Contains JWT authentication logic, authentication filters, user principals, and related security classes.

- **user**  
  Contains functionality related to users, organizations, roles, and join requests. Includes controllers, services, repositories, DTOs, mappers, and models.

- **common**  
  Contains shared domain functionality such as checklists, tasks, temperature measurements, temperature zones, and documents. Includes controllers, services, repositories, DTOs, and models.

- **report**  
  Contains report-related functionality, including deviation reports and report generation logic.

- **exception**  
  Contains custom exceptions and global exception handling.

- **src/test**  
  Contains backend unit and integration tests.


## Frontend Structure

The frontend is a **Vue 3** application responsible for the user interface and client-side interaction with the backend API.

### Main Frontend Folders

- **src/views**  
  Page-level views such as login, registration, dashboard, reports, and admin pages.

- **src/components**  
  Reusable UI components and feature-specific components.

- **src/api**  
  Modules for communicating with backend endpoints (Axios).

- **src/stores**  
  Pinia stores for application state (authentication, notifications, etc.).

- **src/composables**  
  Reusable frontend logic and utilities (e.g., checklists, temperature handling).

- **src/router**  
  Route definitions for the application.

- **src/assets**  
  Styles and static frontend assets.

- **src/__tests__**  
  Frontend unit tests.

- **cypress**  
  End-to-end tests and Cypress support files.


