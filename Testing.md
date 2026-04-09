# Testing

This page gives an overview of how the project is tested and which tools are used to verify functionality in both the frontend and backend.


## Overview

Testing is an important part of the Restaurant Management Application. The project uses both frontend and backend tests to verify that core functionality works as expected.

The testing setup includes:

- Unit testing for isolated logic  
- Component testing for frontend behavior  
- Backend service and controller testing  
- End-to-end testing for complete user flows  

This helps improve reliability and makes it easier to catch regressions during development.


## Frontend Testing

The frontend is tested with:

- **Vitest** for unit and component testing  
- **Cypress** for end-to-end testing  

### Vitest

Vitest is used to test frontend logic and Vue components.

Examples of what is tested in the frontend include:

- Views  
- Reusable components  
- Pinia stores  
- API modules  
- Composables  

This helps verify that the UI and client-side logic behave correctly in isolation.


### Cypress

Cypress is used for end-to-end testing of complete user flows in the browser.

Examples of end-to-end test coverage include:

- Login  
- Registration  
- Onboarding  
- Checklist dashboard flows  
- Document flows  
- Reports  
- Admin join requests  

These tests simulate real usage and verify that multiple parts of the system work together.


## Backend Testing

The backend is tested with:

- **JUnit**  
- **Mockito**  
- **Spring Test support**  

Backend tests cover areas such as:

- Services  
- Controllers  
- Repositories  
- Security logic  

This helps verify business rules, API behavior, persistence logic, and authentication-related functionality.


## Running Tests

### Frontend Unit Tests

```
cd frontend/restaurantapp-frontend
npm run test:unit
```

### Frontend End-to-End Tests

```
cd frontend/restaurantapp-frontend
npm run test:e2e
```

### Backend Tests

```
cd backend
./mvnw test
```


# Test Coverage

The project uses separate coverage tools for the backend and frontend.

- Backend coverage is generated with **JaCoCo**  
- Frontend coverage is generated with **Vitest (V8 coverage)**  

---

## Backend Coverage

The backend uses JaCoCo through Maven.

To generate the backend coverage report, run:

```
cd backend
./mvnw test
```

If Maven Wrapper is not used:

```
mvn test
```

**After the tests finish, the JaCoCo report is generated at:**

```
After the tests finish, the JaCoCo report is generated at:
```

## Frontend Coverage

The frontend uses Vitest with coverage support.

To generate the frontend coverage report, run:

```
cd frontend/restaurantapp-frontend
npx vitest run –coverage
```

After the tests finish, the coverage report is generated at:
```
frontend/restaurantapp-frontend/coverage/index.html
```


## Summary

The project uses a combination of frontend and backend testing to verify both isolated logic and complete user workflows.

- **Frontend:** Vitest and Cypress  
- **Backend:** JUnit, Mockito, and Spring testing tools  

Together, these tests help maintain reliability, improve confidence during development, and reduce the risk of regressions.

