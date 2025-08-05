# Architecture

This page provides a comprehensive overview of the ft-Transcendence system architecture, illustrating how the microservices communicate and interact to deliver a real-time multiplayer Pong experience.

## System Overview

The ft-Transcendence application follows a **microservices architecture** pattern, where each service is responsible for a specific domain and communicates through well-defined APIs and events. All services are containerized using Docker and orchestrated with Docker Compose.

## High-Level Architecture Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        Client[Web Browser<br/>HTTPS Client]
    end
    
    subgraph "Gateway Layer"
        Gateway[API Gateway<br/>Port 443<br/>HTTPS Only]
    end
    
    subgraph "Application Layer"
        Auth[Auth Service<br/>Authentication & JWT]
        UserMgmt[User Management<br/>Profiles & Avatars]
        Game[Game Service<br/>WebSocket Gateway<br/>Real-time Pong Engine]
        Tournament[Tournament Service<br/>Match Organization]
    end
    
    subgraph "Infrastructure Layer"
        EventBus[Event Bus<br/>Inter-service Communication]
        Redis[Redis Cache<br/>Session & Data Cache]
        DB1[(SQLite DB<br/>Auth Data)]
        DB2[(SQLite DB<br/>User Data)]
        DB3[(SQLite DB<br/>Game Data)]
        DB4[(SQLite DB<br/>Tournament Data)]
    end
    
    Client -.->|HTTPS API| Gateway
    Client -.->|Direct WSS| Game
    Gateway -->|Route Auth Requests| Auth
    Gateway -->|Route User Requests| UserMgmt
    Gateway -->|Route Tournament Requests| Tournament
    Gateway -->|Serve Static Frontend| Client
    
    Auth --> DB1
    UserMgmt --> DB2
    Game --> DB3
    Tournament --> DB4
    
    Auth -.->|Events| EventBus
    UserMgmt -.->|Events| EventBus
    Game -.->|Events| EventBus
    Tournament -.->|Events| EventBus
    
    EventBus -.->|Subscribe| Auth
    EventBus -.->|Subscribe| UserMgmt
    EventBus -.->|Subscribe| Game
    EventBus -.->|Subscribe| Tournament
    
    Auth --> Redis
    UserMgmt --> Redis
    Game --> Redis
    Tournament --> Redis

    style Client fill:#e1f5fe
    style Gateway fill:#f3e5f5
    style Auth fill:#e8f5e8
    style UserMgmt fill:#e8f5e8
    style Game fill:#e8f5e8
    style Tournament fill:#e8f5e8
    style EventBus fill:#fff3e0
    style Redis fill:#fff3e0
```

## Service Communication Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant A as Auth Service
    participant U as User Management
    participant GM as Game Service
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
    GM->>E: Publish game_event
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
- **Database Per Service**: Each service has its own data store

<p align="center">
<a href="https://github.com/pin3dev/42_ft-Transcendence/wiki">← Back to Documentation</a> • 
<a href="https://github.com/pin3dev/42_ft-Transcendence/wiki/services">Services Overview ➡️</a>
</p>
