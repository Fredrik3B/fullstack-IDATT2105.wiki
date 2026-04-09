# Authentication and Authorization

This page explains how users are authenticated and how access to different parts of the system is controlled.

## Overview

The system uses authentication to verify who a user is and authorization to determine what that user is allowed to do.

- Authentication is handled with email and password login  
- Authorization is based on JWT tokens and user roles  

This allows the system to:

- Verify user identity  
- Protect backend endpoints  
- Control access to administrative and organization-specific features  
- Keep user sessions secure across requests  


```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant Database

    User->>Frontend: Enter email and password
    Frontend->>Backend: POST /api/auth/login
    Backend->>Database: Validate user credentials
    Database-->>Backend: User found / password valid
    Backend-->>Frontend: Access token + refresh token
    Frontend-->>User: Logged in

    Frontend->>Backend: Request protected endpoint with Bearer token
    Backend->>Backend: Validate JWT
    Backend-->>Frontend: Protected data

    Frontend->>Backend: POST /api/auth/refresh
    Backend-->>Frontend: New access token

    Frontend->>Frontend: Refresh fails
    Frontend-->>User: Logged out

```




## Authentication Flow

The authentication flow works as follows:

1. A user enters their email and password in the frontend  
2. The frontend sends the credentials to the backend  
3. The backend validates the credentials  
4. If the login is successful, the backend returns an access token  
5. The frontend uses the token for authenticated API requests  
6. When the access token expires, the frontend attempts to refresh it  
7. If refresh fails, the user is logged out  


## Login

Users log into the system using:

- Email  
- Password  

The backend checks the submitted credentials against stored user data. If the credentials are valid, the user receives authentication tokens that allow access to protected resources.


## JWT-Based Authentication

The system uses **JSON Web Tokens (JWT)** for authentication.

The JWT is used to identify the authenticated user in later requests. It contains information that the backend can validate, such as:

- User identity  
- Organization context  
- Assigned roles  

Authenticated requests include the access token in the `Authorization` header.


## Refresh Token Handling

The system also supports token refresh.

This means that when the access token expires, the frontend can request a new one without forcing the user to log in again immediately.

This helps improve user experience while still keeping access tokens short-lived.

If the refresh request fails, the session is considered invalid and the user is logged out.


## Authorization

Authorization determines what an authenticated user is allowed to do.

The system uses **role-based access control**, which means that different users can have different permissions depending on their assigned roles.

Examples of authorization use in the system include:

- Access to admin functionality  
- Handling organization membership requests  
- Restricting sensitive actions to specific users  
- Allowing only authenticated users to access protected modules  


## Roles

A user can have one or more roles.

Roles are used by the backend when deciding whether a request should be allowed.

Examples of role usage:

- Normal operational access  
- Organization administration  
- Permission to review or resolve join requests  

The exact available roles are defined in the backend domain model and used by the security layer.


## Protected Endpoints

Not all backend endpoints are publicly available.

The security layer protects routes that require authentication. Public endpoints are typically limited to:

- Login  
- Registration  
- Public API documentation (where allowed)  

All other endpoints require a valid authenticated request.


## Frontend Responsibility

The frontend is responsible for:

- Collecting login credentials  
- Storing authentication state  
- Attaching the access token to outgoing requests  
- Attempting token refresh when needed  
- Logging the user out if authentication fails  

This ensures that protected requests work correctly and that the user session remains active.


## Backend Responsibility

The backend is responsible for:

- Validating login credentials  
- Generating JWT tokens  
- Validating incoming tokens  
- Extracting user and role information from tokens  
- Blocking unauthorized access to protected endpoints  

This ensures that security decisions are enforced on the server side.

## Summary

Authentication and authorization are central parts of the system.

- **Authentication** verifies who the user is  
- **Authorization** determines what the user is allowed to do  

Together, they protect the application and ensure that users only access the features and data they are permitted to use.