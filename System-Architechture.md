# System Architecture

This page describes how the main parts of the system work together at a high level.

```mermaid
flowchart LR

    U[User]
    F[Frontend<br/>Vue 3 + Vite]
    B[Backend API<br/>Spring Boot]
    D[(MySQL Database)]
    S[Swagger / OpenAPI]
    W[Live Website<br/>internkontroll.site]

    U --> F
    F -->|HTTP / JSON| B
    B --> D
    B --> S
    W --> F

```


## Overview

The Restaurant Management Application is built as a full-stack web application with a separate frontend and backend.

The system consists of:

- A Vue 3 frontend for the user interface  
- A Spring Boot backend for API endpoints, business logic, and security  
- A MySQL database for persistent storage  
- JWT-based authentication for secure access control  
- A deployed website for live access and demonstration  

The frontend communicates with the backend through HTTP requests, and the backend interacts with the database to store and retrieve application data.


## High-Level Architecture

At a high level, the system follows this flow:

1. The user interacts with the frontend in the browser  
2. The frontend sends API requests to the backend  
3. The backend processes the request, applies business logic, and validates access  
4. The backend reads from or writes to the database  
5. The backend returns a response to the frontend  
6. The frontend updates the user interface based on the result  


## Main Components

### Frontend

The frontend is responsible for:

- Rendering the user interface  
- Handling navigation between pages  
- Managing local application state  
- Sending requests to backend endpoints  
- Displaying returned data such as checklists, reports, and documents  

**Main frontend technologies:**

- Vue 3  
- Vue Router  
- Pinia  
- Axios  


### Backend

The backend is responsible for:

- Exposing REST API endpoints  
- Handling authentication and authorization  
- Applying business rules  
- Managing domain logic  
- Communicating with the database  
- Generating data for reports and operational modules  

**Main backend technologies:**

- Java  
- Spring Boot  
- Spring Security  
- Spring Data JPA  


### Database

The database is responsible for storing persistent application data such as:

- Users  
- Organizations  
- Roles  
- Checklists  
- Tasks  
- Temperature measurements  
- Documents  
- Deviation reports  

The main database solution is **MySQL**.


## Authentication and Security

The system uses **JWT-based authentication**.

This means:

- Users log in with email and password  
- The backend validates credentials  
- The backend issues an access token  
- Authenticated requests include the token  
- Protected endpoints require valid authentication and authorization  

The backend also uses **role-based access control** to restrict access to certain actions and resources.


## Request Flow Example

A typical request flow looks like this:

1. A user logs into the frontend  
2. The frontend sends login credentials to the backend  
3. The backend authenticates the user and returns a JWT access token  
4. The frontend stores the token and includes it in later API requests  
5. The user opens a checklist page  
6. The frontend requests checklist data from the backend  
7. The backend validates the token, loads data from the database, and returns the response  
8. The frontend renders the checklist for the user  


