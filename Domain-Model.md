# Domain Model

This page gives a high-level overview of the main concepts in the system and how they relate to each other.

The domain model of the Restaurant Management Application is centered around an organization and the operational routines connected to it, such as users, checklists, temperature logging, documents, and deviation reports.


## Main Entities

### Organization

An organization represents a restaurant or workplace in the system.

It is the main boundary for most application data, including users, checklists, documents, and reports.


### User

A user represents a person who can log into the system and use its features.

Each user belongs to an organization and can be assigned one or more roles.


### Role

A role defines what permissions a user has in the system.

Roles are used to control access to administrative and operational functionality.


### Join Request

A join request represents a request from a user to join an organization.

It allows organizations to control onboarding and membership approval.


### Checklist

A checklist represents a recurring routine or control process within an organization.

Checklists are used for tasks related to operations, compliance, and internal control.


### Task Template

A task template represents a reusable task definition that can be attached to one or more checklists.

It defines what should be done, while the actual execution is tracked separately.


### Activated Task

An activated task represents a concrete task instance for a specific checklist and period.

It is used to track whether a task has been completed, flagged, or remains active.


### Temperature Zone

A temperature zone represents a named area or unit where temperature measurements are relevant, such as a fridge or freezer.


### Temperature Measurement

A temperature measurement represents a recorded temperature value linked to a checklist task.

It helps document food safety and operational compliance.


### Document

A document represents a stored or linked resource connected to an organization.

Documents are used for routines, guidelines, compliance files, and other important materials.


### Deviation Report

A deviation report represents an incident, issue, or non-conformity recorded in the system.

It is used to document problems and support follow-up actions.


## Key Relationships

The main relationships in the domain are:

- An organization contains users, checklists, documents, join requests, and deviation reports  
- A user belongs to an organization and can have multiple roles  
- A checklist belongs to an organization and uses task templates  
- Activated tasks are created from task templates and linked to checklists  
- Temperature measurements are recorded on activated tasks  
- Documents and deviation reports belong to an organization and are connected to user activity  

## Domain Model Diagram

```mermaid
classDiagram

class Organization
class User
class Role
class JoinRequest
class Checklist
class TaskTemplate
class ActivatedTask
class TemperatureZone
class TemperatureMeasurement
class Document
class DeviationReport

Organization "1" --> "*" User : members
User "*" --> "*" Role : roles
Organization "1" --> "*" JoinRequest : join requests

Organization "1" --> "*" Checklist : checklists
Checklist "*" --> "*" TaskTemplate : uses
Checklist "1" --> "*" ActivatedTask : activated tasks
TaskTemplate "1" --> "*" ActivatedTask : templates
TaskTemplate "*" --> "0..1" TemperatureZone : zone
ActivatedTask "1" --> "*" TemperatureMeasurement : measurements
User "1" --> "*" TemperatureMeasurement : recorded by

Organization "1" --> "*" Document : documents
User "1" --> "*" Document : uploaded by

Organization "1" --> "*" DeviationReport : deviation reports
User "1" --> "*" DeviationReport : reported by

```

## Summary

The domain model defines the main building blocks of the system and provides a shared understanding of how restaurant operations, compliance routines, and user management are represented in the application.