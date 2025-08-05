# Architecture

This page provides a comprehensive overview of the ft-Transcendence system architecture, illustrating how the microservices communicate and interact to deliver a real-time multiplayer Pong experience.

## System Overview

The ft-Transcendence application follows a **microservices architecture** pattern, where each service is responsible for a specific domain and communicates through well-defined APIs and events. All services are containerized using Docker and orchestrated with Docker Compose.

## General Architecture Diagram

```mermaid
graph TB
    Client[Web Browser<br/>HTTPS Client]
    
    subgraph "Gateway Layer"
        APIGatewayHTTP[API Gateway<br/>Port 443]
        WebSocketGateway[WebSocket Gateway<br/>Port 443]
    end
    
    subgraph "Application Layer"
        Auth[Auth Service<br/>Authentication & JWT]
        UserMgmt[User Management<br/>Profiles & Avatars]
        Game[Game Service<br/>Real-time Pong Engine]
        Tournament[Tournament Service<br/>Match & Tournament Persistence]
    end

    subgraph "Infrastructure Layer (DB)"
        DB1[(SQLite DB<br/>Auth Data)]
        DB2[(SQLite DB<br/>User Data)]
        DB3[(SQLite DB<br/>Tournament Data)]
    end

    %% Connections
    Client -->|HTTPS| APIGatewayHTTP
    Client <-->|WSS| WebSocketGateway
    APIGatewayHTTP --> Auth
    APIGatewayHTTP --> UserMgmt
    APIGatewayHTTP --> Tournament
    WebSocketGateway <--> Game
    Auth --> DB1
    UserMgmt --> DB2
    Tournament --> DB3

    %% Styling
    style Client fill:#e1f5fe
    style APIGatewayHTTP fill:#f3e5f5
    style WebSocketGateway fill:#f3e5f5
    style Auth fill:#e8f5e8
    style UserMgmt fill:#e8f5e8
    style Game fill:#e8f5e8
    style Tournament fill:#e8f5e8
```

## Internal Architecture Diagram

```mermaid
graph TB   
    subgraph "Application Layer"
        Auth[Auth Service<br/>Authentication & JWT]
        UserMgmt[User Management<br/>Profiles & Avatars]
        Game[Game Service<br/>Real-time Pong Engine]
        Tournament[Tournament Service<br/>Match & Tournament Persistence]
    end

    subgraph "Infrastructure Layer (Redis)"
        EventBus[Redis Pub/Sub]
        Redis[Redis Cache]
    end

    %% Connections
    Auth <--> EventBus
    UserMgmt <--> EventBus
    Tournament <--> EventBus
    Game <--> EventBus
    Auth --> Redis
    UserMgmt --> Redis
    Tournament --> Redis
    Game --> Redis


    %% Styling
    style Auth fill:#e8f5e8
    style UserMgmt fill:#e8f5e8
    style Game fill:#e8f5e8
    style Tournament fill:#e8f5e8
```

## Technology Stack

```mermaid
mindmap
  root((ft-Transcendence))
    Frontend
      TypeScript
      Vue.js
      Vite
      Tailwind CSS
      WebSocket Client
    Backend
      Node.js
      Fastify Framework
      WebSocket Server
      JWT Authentication
      Prisma ORM
    Infrastructure  
      Docker
      Docker Compose
      Redis Cache
      Redis Pub/Sub
      SQLite Database
      Event-Driven Architecture
    Security
      HTTPS/SSL
      JWT Tokens
      2FA Authentication
      CORS Protection
      Input Validation
    Real-time Features
      WebSocket Communication
      Live Game Updates
      User Presence Tracking
      Tournament Notifications
```

## Key Architectural Patterns

### 1. **Microservices Pattern**
- Each service handles a specific business domain
- Services communicate via HTTP APIs and events  
- Independent deployment and scaling
- Service isolation and fault tolerance

### 2. **API Gateway Pattern**
- Single entry point for RESTful API requests
- Request routing and load balancing for HTTP endpoints
- Cross-cutting concerns (SSL, CORS, authentication for REST APIs)
- Static frontend serving and API proxying

### 3. **WebSocket Gateway Pattern (within Game Service)**
- Direct WebSocket connections bypass the API Gateway
- JWT token validation handled internally by the Game Service
- Real-time communication with built-in authentication
- Game-specific protocol handling and message routing
- Stateless design - no persistent data storage, uses events for data persistence

### 4. **Event-Driven Architecture**
- Asynchronous communication between services
- Event sourcing for audit trails
- Loose coupling between components
- Real-time notifications and updates

### 5. **Domain-Driven Design (DDD)**
- Clear separation of business domains
- Domain models encapsulate business logic
- Application services orchestrate use cases
- Infrastructure layer handles technical concerns

### 6. **CQRS (Command Query Responsibility Segregation)**
- Separate read and write operations
- Optimized data models for different use cases
- Event sourcing for state changes
- Eventual consistency between services

## Security Architecture

The application implements multiple layers of security:

- **HTTPS/SSL**: All communications are encrypted using TLS certificates
- **JWT Authentication**: Stateless authentication with signed tokens
- **Two-Factor Authentication**: Additional security layer for user accounts
- **CORS Protection**: Controlled cross-origin resource sharing
- **Input Validation**: Server-side validation of all user inputs
- **Service Isolation**: Each service runs in its own container with limited permissions

## Scalability Considerations

The architecture supports horizontal scaling through:

- **Stateless Services**: All services are designed to be stateless
- **Event-Driven Communication**: Asynchronous messaging reduces coupling
- **Caching Layer**: Redis cache reduces database load
- **Container Orchestration**: Easy deployment and scaling with Docker
- **Database Per Service**: Each service has its own data store (except Game Service which is stateless)
- **Event-Driven Data Persistence**: Game Service persists data through events to appropriate services

<p align="center">
<a href="https://github.com/pin3dev/42_ft-Transcendence/wiki">← Back to Documentation</a> • 
<a href="https://github.com/pin3dev/42_ft-Transcendence/wiki/services">Services Overview ➡️</a>
</p>
