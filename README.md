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
