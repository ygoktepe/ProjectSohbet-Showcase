# ProjectSohbet Architecture

This document presents a high-level overview of the ProjectSohbet architecture.

The production source code is maintained in a private repository. Internal implementation details, credentials, infrastructure secrets and security-sensitive configurations are intentionally excluded.

## Architectural Goals

ProjectSohbet is designed around the following principles:

- Clear separation of responsibilities
- Independently testable application layers
- Maintainable and extensible domain logic
- Secure identity and authorization flows
- Real-time communication
- Responsive web experiences
- Reliable local and production infrastructure
- Observable and testable system behavior

## System Overview

ProjectSohbet consists of a modern Angular web client, an ASP.NET Core backend and supporting data and infrastructure services.

```text
Users
  |
  v
Angular Web Client
  |
  | HTTPS / REST / SignalR
  v
ASP.NET Core API
  |
  +-------------------------------+
  |                               |
  v                               v
Application Layer             Real-Time Layer
  |                               |
  v                               v
Domain Layer                   SignalR
  |
  v
Persistence and Infrastructure
  |
  +-------------+-------------+-------------+
  |             |             |             |
  v             v             v             v
PostgreSQL     Redis         MinIO        Mailpit
```

## Frontend

The frontend is built with Angular and TypeScript.

Its responsibilities include:

- Guest and member entry flows
- Room discovery and switching
- Real-time room participant presentation
- Chat and message composition
- Social, notification and profile panels
- Responsive desktop and mobile layouts
- Loading, empty, restricted and error states
- Accessible keyboard and form interactions

The frontend communicates with the backend through REST APIs and real-time SignalR connections.

## Backend

The backend is built with ASP.NET Core and C#.

Its responsibilities include:

- Identity and session management
- Guest and member account behavior
- Room membership and access policies
- Message validation and delivery
- Presence and real-time events
- Social and notification services
- Authorization and security policies
- Persistence and infrastructure integration

## Application Layer

The application layer coordinates product use cases without depending directly on presentation concerns.

Examples include:

- Creating and restoring user sessions
- Resolving nickname availability
- Joining and leaving rooms
- Applying room access rules
- Upgrading Guest identities to Member accounts
- Sending and retrieving visible messages
- Managing user preferences

## Domain Layer

The domain layer contains the core business rules of ProjectSohbet.

The domain model represents concepts such as:

- Users and identities
- Guest and Member account types
- Sessions
- Rooms
- Room memberships
- Messages
- Presence
- Access policies
- Social relationships
- Notifications

Domain rules are kept separate from user interface and infrastructure concerns.

## Persistence

PostgreSQL is used as the primary relational database.

Entity Framework Core provides:

- Data access
- Entity mapping
- Database migrations
- Transaction management
- Query composition

Database changes are maintained through versioned migrations and controlled schema evolution.

## Real-Time Communication

SignalR supports real-time communication between the backend and connected web clients.

Real-time features include:

- Room presence updates
- Participant count changes
- Room context refreshes
- Message delivery
- Connection lifecycle events

The system keeps persistent business state separate from transient connection state.

## Redis

Redis supports fast, temporary and distributed application state.

Potential responsibilities include:

- Presence coordination
- Session-related temporary data
- Distributed caching
- Real-time scaling support
- Rate-limiting state

## Object Storage

MinIO provides S3-compatible object storage for local development and infrastructure testing.

It can support media and file-oriented features without storing large binary content directly in the relational database.

## Local Development Infrastructure

The local development environment is containerized with Docker.

Supporting services include:

- PostgreSQL
- Redis
- MinIO
- Mailpit

This provides a repeatable local environment while keeping the application services independently testable.

## Testing Strategy

ProjectSohbet uses multiple levels of automated verification:

- Domain and application tests
- Backend integration tests
- API contract tests
- Angular unit tests
- Angular component tests
- Authentication and authorization tests
- Database migration checks
- Formatting and linting checks
- Release builds
- Dependency and security validation

Targeted tests are used during development. Broader regression and verification suites are run at controlled milestones.

## Security Principles

The system is developed with the following security principles:

- Secrets are not stored in source control
- Sensitive credentials are supplied through environment configuration
- Authorization is enforced by the backend
- User input is validated on both frontend and backend
- Guest and Member identities follow separate security rules
- Private source code and infrastructure configuration remain restricted
- Security-sensitive implementation details are excluded from this showcase repository

## Deployment Direction

The architecture is designed to support independently deployable application components.

A production environment may include:

```text
Web Client
    |
Reverse Proxy / Gateway
    |
ASP.NET Core API
    |
PostgreSQL · Redis · Object Storage
```

Deployment details will evolve as the product approaches production readiness.

## Repository Policy

This public repository is a product and engineering showcase.

It does not contain:

- Production source code
- Database migrations
- Environment files
- Secrets or credentials
- Internal deployment configuration
- Private security controls
- Operational administration details
