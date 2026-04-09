# Deployment

This page describes how the project is deployed and what is required to run it outside the local development environment.


## Overview

The Restaurant Management Application is deployed as a full-stack web application consisting of:

- A **Vue 3 + Vite frontend**  
- A **Spring Boot backend**  
- A **MySQL database**  

The frontend communicates with the backend via HTTP, and the backend interacts with the database for persistent storage.


## Deployed Website

The live application is available at:

https://internkontroll.site

This serves as the public entry point to the system.


## Deployment Components

The deployed system depends on the following components:

- Frontend application  
- Backend API  
- Database  
- Environment variables  
- CORS and security configuration  


## Database Deployment

The system uses **MySQL** for persistent storage.

- A local development setup is provided via Docker Compose (`compose.yaml`)  
- In production, a running MySQL instance is required  
- The backend must be configured with the correct database connection details  


## CORS Configuration

The backend restricts which origins are allowed to access the API.

Currently allowed origins:

- http://localhost:5173  
- https://internkontroll.site  

This configuration is important when the frontend and backend are deployed separately.


## Deployment Flow

A typical deployment process:

1. Build the frontend production bundle  
2. Build the backend application  
3. Configure environment variables  
4. Deploy the backend  
5. Deploy the frontend  
6. Connect frontend to backend using `VITE_API_BASE_URL`  
7. Verify that the system works correctly  


## Post-Deployment Checks

After deployment, verify the following:

- The frontend loads correctly  
- The frontend can reach the backend API  
- Login and authentication work  
- Protected endpoints require authentication  
- Database connectivity is working  
- File and document functionality works (if applicable)  
- CORS settings allow the deployed frontend  


## Summary

Deployment requires both the frontend and backend to be correctly built and configured, along with a running MySQL database.

The live system is available at:

https://internkontroll.site

Proper configuration of environment variables, database access, and CORS is essential for the system to function correctly in production.
