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

## Architecture Navigation

Explore the detailed architecture documentation:

<p align="center">
<a href="https://github.com/pin3dev/42_ft-Transcendence/wiki/architectural-patterns">🏗️ Architectural Patterns</a> • 
<a href="https://github.com/pin3dev/42_ft-Transcendence/wiki/service-communication">📡 Service Communication</a> • 
<a href="https://github.com/pin3dev/42_ft-Transcendence/wiki/security-architecture">🔐 Security Architecture</a> • 
<a href="https://github.com/pin3dev/42_ft-Transcendence/wiki/deployment-architecture">🐳 Deployment Architecture</a>
</p>

<p align="center">
<a href="https://github.com/pin3dev/42_ft-Transcendence/wiki">← Back to Documentation</a> • 
<a href="https://github.com/pin3dev/42_ft-Transcendence/wiki/services">Services Overview ➡️</a>
</p>

## Service Communication Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant A as Auth Service
    participant U as User Management
    participant GM as Game Service
    participant T as Tournament Service
    participant E as Event Bus
    
    Note over C,E: User Authentication Flow
    C->>G: POST /auth/login
    G->>A: Forward login request
    A->>A: Validate credentials
    A->>G: Return JWT token
    G->>C: Return authenticated response
    
    Note over C,E: Game Session Flow
    C->>GM: Direct WebSocket connection
    GM->>GM: Validate JWT token internally
    GM->>E: Publish user_connected event
    E->>U: Notify user online
    GM->>C: WebSocket established
    
    Note over C,E: Real-time Game Update
    C->>GM: Game input via WebSocket
    GM->>GM: Process game logic
    GM->>C: Broadcast game state
    GM->>E: Publish game_result event
    E->>Tournament: Store match results
    E->>U: Update user statistics
```

## Data Flow Architecture

```mermaid
flowchart LR
    subgraph "Frontend"
        UI[User Interface]
        Router[Vue Router]
        Store[State Management]
    end
    
    subgraph "API Layer"
        REST[REST API Endpoints]
        WS[WebSocket Handlers]
        Proxy[Service Proxy]
    end
    
    subgraph "Business Logic"
        AuthLogic[Authentication Logic]
        GameLogic[Game Engine Logic]
        UserLogic[User Management Logic]
        TournamentLogic[Tournament Logic]
    end
    
    subgraph "Data Layer"
        Cache[Redis Cache]
        Events[Event Stream]
        Persistence[Database Persistence]
    end
    
    UI --> Router
    Router --> Store
    Store --> REST
    Store --> WS
    
    REST --> Proxy
    WS --> Proxy
    Proxy --> AuthLogic
    Proxy --> GameLogic
    Proxy --> UserLogic
    Proxy --> TournamentLogic
    
    AuthLogic --> Cache
    GameLogic --> Cache
    UserLogic --> Cache
    TournamentLogic --> Cache
    
    AuthLogic --> Events
    GameLogic --> Events
    UserLogic --> Events
    TournamentLogic --> Events
    
    AuthLogic --> Persistence
    GameLogic --> Persistence
    UserLogic --> Persistence
    TournamentLogic --> Persistence

    style UI fill:#e3f2fd
    style AuthLogic fill:#e8f5e8
    style GameLogic fill:#e8f5e8
    style UserLogic fill:#e8f5e8
    style TournamentLogic fill:#e8f5e8
    style Cache fill:#fff8e1
    style Events fill:#fff8e1
    style Persistence fill:#f1f8e9
```

## Container Architecture

```mermaid
graph TB
    subgraph "Docker Host"
        subgraph "Frontend Container"
            FE[Frontend Builder<br/>Static Assets]
        end
        
        subgraph "Gateway Container"
            GW[Fastify Server<br/>Reverse Proxy<br/>SSL Termination]
        end
        
        subgraph "Auth Container"
            AS[Fastify Server<br/>JWT Management<br/>2FA Logic]
        end
        
        subgraph "User Management Container"
            UM[Fastify Server<br/>Profile Management<br/>Avatar Storage]
        end
        
        subgraph "Game Container"
            GS[Node.js Server<br/>WebSocket Gateway<br/>JWT Validation<br/>Game Engine]
        end
        
        subgraph "Tournament Container"
            TS[Fastify Server<br/>Match Organization<br/>Bracket Management]
        end
        
        subgraph "Event Bus Container"
            EB[Redis Pub/Sub<br/>Message Broker]
        end
        
        subgraph "Shared Volume"
            Vol[Frontend Assets<br/>Avatar Storage<br/>SSL Certificates]
        end
    end
    
    subgraph "External Network"
        Internet[Internet<br/>Port 443]
    end
    
    subgraph "Internal Network"
        Internal[Docker Network<br/>Service Discovery]
    end
    
    Internet --> GW
    Internet -.->|Direct WSS| GS
    GW --> Internal
    AS --> Internal
    UM --> Internal
    GS --> Internal  
    TS --> Internal
    EB --> Internal
    
    GW -.-> Vol
    UM -.-> Vol
    FE -.-> Vol

    style FE fill:#e1f5fe
    style GW fill:#f3e5f5
    style AS fill:#e8f5e8
    style UM fill:#e8f5e8
    style GS fill:#e8f5e8
    style TS fill:#e8f5e8
    style EB fill:#fff3e0
    style Vol fill:#f9fbe7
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
