# API Overview

This page provides a high-level overview of the backend API and explains the purpose of the main endpoint groups in the system.

The API is documented in more detail using Swagger / OpenAPI. This page focuses on explaining what the endpoints are used for and how they support the application.


## Swagger Documentation

When the backend is running locally, the Swagger UI is available at:

http://localhost:8080/swagger-ui/index.html

Swagger can be used to:

- View all available endpoints  
- Inspect request and response models  
- Test endpoints directly  
- Understand required parameters and request bodies  


## API Purpose

The backend API is responsible for:

- Authenticating users  
- Managing organizations and memberships  
- Handling checklist and task operations  
- Recording temperature measurements  
- Managing documents  
- Generating reports and handling deviation reporting  

The frontend communicates with the backend through HTTP requests and uses the responses to render and update the user interface.


## Main Endpoint Groups

### Authentication Endpoints

Authentication endpoints handle login, registration, and token-related operations.

These endpoints are used to:

- Register new users  
- Log users in  
- Refresh authentication tokens  
- Return information about the authenticated user session  

**Typical attributes:**

- Email  
- Password  
- First name / Last name  
- Authentication tokens  
- User information  


### Organization Endpoints

Organization endpoints manage organizations and membership.

These endpoints are used to:

- Create a new organization  
- Join an existing organization  
- View join requests  
- Approve or reject join requests  
- Manage members and roles  

**Typical attributes:**

- Name  
- Join code  
- Organization ID  
- User ID  
- Role information  
- Join request status  


### Checklist Endpoints

Checklist endpoints handle checklist management and workflows.

These endpoints are used to:

- Create checklists  
- Fetch checklist data  
- Update checklist configuration  
- Manage recurring routines  
- Display active checklists  

**Typical attributes:**

- Name  
- Description  
- Frequency  
- Compliance area  
- Checklist state  
- Active period information  


### Task Endpoints

Task endpoints handle both reusable templates and active tasks.

These endpoints are used to:

- Create and update task templates  
- Connect tasks to checklists  
- Activate tasks for specific periods  
- Mark tasks as completed or flagged  

**Typical attributes:**

- Title  
- Section type  
- Period key  
- Completed / flagged status  
- Task metadata  


### Temperature Endpoints

Temperature endpoints manage temperature zones and measurements.

These endpoints are used to:

- Create and manage temperature zones  
- Record temperature values  
- Fetch temperature history  
- Link measurements to checklist tasks  

**Typical attributes:**

- Name  
- Zone type  
- Target min / max  
- Temperature value (°C)  
- Measurement timestamp  


### Document Endpoints

Document endpoints handle files and external resources.

These endpoints are used to:

- Upload documents  
- Retrieve document metadata  
- Access stored files  
- Manage categorized documentation  

**Typical attributes:**

- Name  
- Description  
- Category  
- Module  
- External URL  
- File type  
- Expiry date  


### Report Endpoints

Report endpoints provide insights and summaries.

These endpoints are used to:

- Generate reports  
- Summarize checklist completion  
- Show unresolved items  
- Display deviations and temperature trends  

**Typical attributes:**

- Reporting period  
- Checklist summaries  
- Unresolved items  
- Deviation data  
- Temperature trends  


### Deviation Reporting Endpoints

Deviation endpoints handle incident reporting.

These endpoints are used to:

- Create deviation reports  
- Store incident information  
- Link deviations to users and organizations  
- Support follow-up actions  

**Typical attributes:**

- Deviation name  
- Severity  
- Occurrence time  
- Description  
- Immediate action  
- Corrective measures  


## Request and Response Models

Each endpoint group uses structured models for communication.

- **Request models** define data sent to the backend  
- **Response models** define data returned to the frontend  
- **DTOs** are used to separate API contracts from internal data models  

These models are visible in Swagger and help make the API easier to understand and maintain.


## Security and Protected Endpoints

Most endpoints require authentication.

This means:

- The user must be logged in  
- A valid JWT access token must be included  
- Some endpoints require specific roles or permissions  

Public endpoints are typically limited to authentication and documentation.


## Summary

The API is organized into clear endpoint groups that support the main features of the application:

- Authentication  
- Organizations  
- Checklists and tasks  
- Temperature logging  
- Documents  
- Reports  
- Deviation handling  

Swagger provides the detailed technical reference, while this page explains the API at a higher level.