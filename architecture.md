# Architecture

This page provides a comprehensive overview of the ft-Transcendence system architecture, illustrating how the microservices communicate and interact to deliver a real-time multiplayer Pong experience.

## System Overview

The ft-Transcendence application follows a **microservices architecture** pattern, where each service is responsible for a specific domain and communicates through well-defined APIs and events. All services are containerized using Docker and orchestrated with Docker Compose.

### Architectural Principles

The system is built around several key architectural principles:

- **Single Responsibility**: Each microservice handles one specific business domain
- **Loose Coupling**: Services communicate through well-defined interfaces and events
- **High Cohesion**: Related functionality is grouped together within services
- **Scalability**: Horizontal scaling capabilities through stateless design
- **Fault Tolerance**: Service isolation prevents cascading failures
- **Technology Diversity**: Each service can use the most appropriate technology stack

## General Architecture Diagram

This diagram shows the high-level architecture and external communication flows:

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

### External Communication Patterns

- **HTTPS API Requests**: All REST API calls go through the API Gateway for routing, authentication, and load balancing
- **WebSocket Connections**: Real-time game communication connects directly to the Game Service's WebSocket Gateway
- **Database Access**: Each service has exclusive access to its own database, ensuring data isolation and service autonomy

## Internal Architecture Diagram

This diagram illustrates the internal service communication through events and caching:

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

### Internal Communication Patterns

- **Event-Driven Communication**: Services publish and subscribe to events through Redis Pub/Sub for loose coupling
- **Shared Caching**: Redis serves as a distributed cache for session data, user presence, and frequently accessed information
- **Asynchronous Processing**: Events enable asynchronous processing of cross-service operations without blocking main workflows

