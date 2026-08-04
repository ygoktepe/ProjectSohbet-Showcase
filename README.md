# ProjectSohbet

ProjectSohbet is a real-time, multi-room social chat platform designed around a fast, accessible and user-focused experience.

The project is currently under active development. Its production source code is maintained in a private repository; this public repository presents the product, technical direction and selected interface previews.

## Product Overview

ProjectSohbet provides a modern social chat experience where users can:

- Join the platform as a guest with a nickname
- Enter a default community room immediately
- Move between public and restricted chat rooms
- View room participants in real time
- Use social, private messaging and notification panels without leaving the chat
- Upgrade a guest identity to a protected member account
- Access responsive desktop and mobile interfaces

## Current Features

- Guest and member authentication flows
- Real-time room presence
- Multi-room discovery and switching
- Public and member-only room access
- Guest nickname and alias management
- Room membership lifecycle
- Private messaging surfaces
- Social and notification panels
- Responsive desktop and mobile layouts
- Light and dark theme support
- Docker-based local infrastructure

## Technology Stack

### Backend

- C#
- .NET
- ASP.NET Core
- Entity Framework Core
- PostgreSQL
- Redis
- SignalR

### Frontend

- Angular
- TypeScript
- HTML
- CSS

### Infrastructure

- Docker
- GitHub Actions
- MinIO
- Mailpit

### Architecture

- Clean Architecture
- Domain-Driven Design
- REST APIs
- Real-time communication
- Integration and component testing

## Architecture Overview

For a higher-level technical overview, see the [ProjectSohbet Architecture](docs/architecture.md) document.

ProjectSohbet is organized around independently testable backend, frontend and infrastructure layers.

```text
Angular Web Client
        |
ASP.NET Core API
        |
Application and Domain Layers
        |
PostgreSQL · Redis · MinIO
        |
SignalR Real-Time Communication
```

## Documentation

- [Architecture Overview](docs/architecture.md)
- [Product Roadmap](docs/roadmap.md)
- [Product Principles](docs/product-principles.md)
- [Project Changelog](CHANGELOG.md)

## Interface Preview

Interface screenshots and product demonstrations will be added as development milestones are completed.

## Development Status

ProjectSohbet is under active development.

Current work includes:

- Room and presence experience
- Guest and member identity flows
- Messaging interface improvements
- Responsive user experience
- Operational and security hardening

## Source Code

The production source code is private.

This repository intentionally does not include:

- Application source code
- Environment configuration
- Secrets or credentials
- Database migrations
- Internal infrastructure configuration
- Security-sensitive implementation details

## Author

**Yasin Göktepe**

Full-stack developer focused on C#, .NET, Angular, PostgreSQL and real-time web applications.

[LinkedIn](https://www.linkedin.com/in/yasingoktepe/)
