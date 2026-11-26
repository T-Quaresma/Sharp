# SHARP — Shared Agenda Platform

SHARP is a Full Stack web application designed to help users
organize, manage, and share schedules through a collaborative
and structured environment.

Originally developed during my postgraduate program in Full
Stack Development, the project evolved through multiple
development stages, incorporating new features, architectural
improvements, and integrations.


## Project Demonstration

The following video demonstrates SHARP's main features,
user interface, and collaborative schedule management workflow.


https://github.com/user-attachments/assets/14c89a1d-b294-49c0-9c81-d74d5dd367db



## Overview

SHARP allows users to organize their schedules into groups,
activities, and individual appointments.

The application also provides a sharing system that allows
users to invite others to participate in scheduled activities,
while maintaining ownership and access control.

## Main Features

- User registration and authentication
- JWT-based authentication
- Automatically generated public user identifiers
- Group management
- Activity management
- Schedule creation and management
- Schedule sharing through invitations
- Invitation notifications
- Read-only access to shared schedules
- Address lookup through Brazilian postal codes (CEP)
- Persistent database storage
- Docker-based execution

## Architecture

SHARP is composed of three independently containerized
application components and an external API integration.

```mermaid
flowchart TD
    U[User] --> F[React Frontend]
    F --> P[Principal API]
    F --> A[Authentication API]
    A --> P
    P --> A
    P --> DB[(SQLite Database)]
    F -. Address Lookup .-> E[External CEP API]
```

### Frontend

Responsible for the user interface, application navigation,
state management, and communication with the backend APIs.

### Principal API

Responsible for the application's core business logic,
database management, groups, activities, schedules,
invitations, and access control.

### Authentication API

Responsible for user authentication, JWT generation,
token validation, session management, and communication
with the Principal API.


## Project Repositories

SHARP is distributed across three independent repositories,
each responsible for a specific component of the application.

The links below point to the stable release (v1.0.0).

| Component | Technologies | Repository |
|---|---|---|
| Frontend | React, TypeScript, Vite | [sharp-frontend](https://github.com/T-Quaresma/sharp-frontend/tree/release/v1.0.0) |
| Principal API | Python, Flask, SQLAlchemy, SQLite | [sharp-backend](https://github.com/T-Quaresma/sharp-backend/tree/release/v1.0.0) |
| Authentication API | Python, Flask, JWT | [sharp-auth](https://github.com/T-Quaresma/sharp-auth/tree/release/v1.0.0) |

Each repository contains its own documentation,
source code, and execution instructions.

Previous development stages remain available through
the branches and commit history of each repository.

## Technology Stack

### Frontend

- React
- TypeScript
- JavaScript
- CSS
- Vite

### Backend

- Python
- Flask
- Flask OpenAPI3
- SQLAlchemy
- Pydantic
- SQLite

### Authentication

- JSON Web Tokens (JWT)
- Werkzeug
- Password hashing

### Infrastructure and Development Tools

- Docker
- Docker Networks
- Docker Volumes
- Swagger / OpenAPI
- Git
- GitHub

## Running the Application

SHARP can be executed locally using Docker.

The application requires three containers connected
through a shared Docker network.

| Service | Port | Container |
|---|---|---|
| Frontend | 5173 | sharp-frontend |
| Principal API | 5000 | sharp-principal |
| Authentication API | 5001 | sharp-auth |

The SQLite database is stored in a persistent Docker volume.

Detailed execution instructions are available in each
component's repository.

## API Documentation

Once the application is running, the API documentation
can be accessed through Swagger.

- Principal API: http://localhost:5000/openapi/swagger
- Authentication API: http://localhost:5001/openapi/swagger

## Project Evolution

SHARP was developed incrementally throughout my postgraduate
program in Full Stack Development.

Its development involved several stages, including:

- Frontend development and component-based architecture
- Backend development and database modeling
- REST API implementation
- Separation of authentication responsibilities
- External API integration
- Docker containerization
- Public user identification
- Collaborative schedule sharing and access control

The development history is preserved across the branches
and commits of each repository.

## Project Status

Version: 1.0.0

Status: Completed

## Author

Developed by [T-Quaresma](https://github.com/T-Quaresma).

