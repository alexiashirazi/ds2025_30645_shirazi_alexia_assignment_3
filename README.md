# ⚡ Microservices Energy Monitoring Platform

A distributed, containerized microservices platform for managing users, smart metering devices, and monitoring energy consumption. The system features a **Load Balanced** ingestion pipeline, **Real-time WebSocket notifications**, and **AI-driven Customer Support**.

---

## 📚 Table of Contents

1. [System Architecture](#-system-architecture)
2. [Microservices Overview](#-microservices-overview)
3. [Inter-service Communication](#-inter-service-communication)
4. [Docker Swarm Setup (Deployment)](#-docker-swarm-setup-deployment)
5. [API Gateway & Routing](#-api-gateway--routing)
6. [Project Structure](#-project-structure)

---

## 🏗 System Architecture

The system is deployed using **Docker Swarm** for orchestration and high availability. It consists of the following functional modules:

* **Traefik**: Reverse Proxy & API Gateway (Entry point on Port 80).
* **RabbitMQ**: Message broker for asynchronous communication, synchronization, and sensor data load balancing.
* **PostgreSQL**: Dedicated database instances for each microservice to ensure loose coupling.
* **React**: Frontend application.

### High-Level Data Flow
1.  **Sensors** send data to the `Load Balancer`.
2.  **Load Balancer** routes data to a specific `Monitoring Replica` based on Device ID hashing.
3.  **Monitoring Service** processes data and triggers `WebSocket` alerts if limits are exceeded.
4.  **Users** interact via Frontend → Traefik → Microservices.

---

## 🧩 Microservices Overview

### 1. Authentication Service (`authentication`)
* **Port:** `8082`
* **Database:** `auth_db`
* **Responsibilities:** Login, Registration, JWT Token generation.
* **Events:** Publishes `USER_CREATED`, `USER_DELETED` to sync data across services.

### 2. User Service (`user`)
* **Port:** `8080`
* **Database:** `user_db`
* **Responsibilities:** User management (CRUD), Administrator controls.
* **Sync:** Listens to Auth events to maintain a local consistency of user IDs.

### 3. Device Service (`device`)
* **Port:** `8081`
* **Database:** `device_db`
* **Responsibilities:** Device inventory, Mapping users to devices.
* **Events:** Publishes `DEVICE_CREATED`, `MAPPING_CREATED`.

### 4. Load Balancer Service (`load-balancer`)
* **Type:** Internal Utility Service
* **Responsibilities:** The entry point for all sensor data.
* **Routing Logic:** Uses **Consistent Hashing** on `deviceId` to route measurements to specific Monitoring replicas.
    * Input: `monitoring-measurements-queue`
    * Output: `ingest-queue-1`, `ingest-queue-2`, `ingest-queue-3`

### 5. Monitoring Service (`monitoring`)
* **Port:** `8083` (Deployed as 3 Replicas)
* **Database:** `monitoring_db`
* **Responsibilities:** Processing energy data, checking for overconsumption (Max Value), Aggregating hourly data.
* **Scaling:** Deployed as `monitoring-1`, `monitoring-2`, `monitoring-3`, each listening to a dedicated queue.

### 6. WebSocket Service (`websocket`)
* **Port:** `8085`
* **Responsibilities:** Pushing real-time notifications to the frontend via STOMP.
* **Queues:** Consumes `overconsumption-queue` and `ticket-events-queue`.

### 7. Support Service (`support`)
* **Port:** `8084`
* **Database:** `support_db`
* **Responsibilities:** Chat system for users.
* **AI Integration:** Uses **Google Gemini API** to provide automated responses to user tickets.

---

## 🔄 Inter-service Communication

### Synchronous (REST)
* **Frontend → Gateway**: All user interactions go through Traefik (Port 80).
* **Internal**: Minimal direct HTTP calls.

### Asynchronous (RabbitMQ)
1.  **Data Sync (Fanout Exchange):**
    * `sync-exchange` broadcasts User/Device changes to all interested services.
2.  **Sensor Data Pipeline:**
    * `Sensor` → `monitoring-measurements-queue`
    * `Load Balancer` → `ingest-queue-{N}`
    * `Monitoring Replica` → `DB`
3.  **Alerting:**
    * `Monitoring` → `overconsumption-queue` → `WebSocket` → `Frontend Toast`

---

## 🐳 Docker Swarm Setup (Deployment)

This project uses **Docker Swarm** to manage replicas and load balancing.

### 1. Prerequisites
Ensure you are in the root directory.
```bash
# Initialize Swarm (run once)
docker swarm init

# Build the images (Swarm does not build automatically)
docker-compose build

```



---

##  Technologies Used

### Backend
- Java 23
- Spring Boot 3.3
- Spring Security + JWT
- Spring Data JPA + Hibernate
- Spring AMQP (RabbitMQ)
- PostgreSQL

### Infrastructure
- Docker Compose
- Traefik Gateway
- RabbitMQ
- Multi-module Microservices Architecture

### Frontend
- React (containerized)


---

## Project structure
```
demo/
├── .mvn
│   └── wrapper
│       └── maven-wrapper.properties
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com
│   │   │       └── example
│   │   │           └── demo
│   │   │               ├── controllers
│   │   │               │   └── PersonController.java
│   │   │               ├── dtos
│   │   │               │   ├── builders
│   │   │               │   │   └── PersonBuilder.java
│   │   │               │   ├── validators
│   │   │               │   │   ├── annotation
│   │   │               │   │   │   └── AgeLimit.java
│   │   │               │   │   └── AgeValidator.java
│   │   │               │   ├── PersonDetailsDTO.java
│   │   │               │   └── PersonDTO.java
│   │   │               ├── entities
│   │   │               │   └── Person.java
│   │   │               ├── handlers
│   │   │               │   ├── exceptions
│   │   │               │   │   └── model
│   │   │               │   │       ├── CustomException.java
│   │   │               │   │       ├── ExceptionHandlerResponseDTO.java
│   │   │               │   │       └── ResourceNotFoundException.java
│   │   │               │   └── RestExceptionHandler.java
│   │   │               ├── repositories
│   │   │               │   └── PersonRepository.java
│   │   │               ├── services
│   │   │               │   └── PersonService.java
│   │   │               └── DemoApplication.java
│   │   └── resources
│   │       ├── static
│   │       ├── templates
│   │       └── application.properties
│   └── test
│       └── java
│           └── com
│               └── example
│                   └── demo
│                       └── DemoApplicationTests.java
├── .gitattributes
├── .gitignore
├── HELP.md
├── mvnw
├── mvnw.cmd
├── pom.xml
└── postman_collection.json
```

```

device/
├── .idea/
├── .mvn/
│   └── wrapper/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/demo/
│       │       ├── config/
│       │       │   ├── RabbitConfig.java
│       │       │   └── SecurityConfig.java
│       │       ├── controllers/
│       │       │   ├── DeviceController.java
│       │       │   └── UserController.java
│       │       ├── dtos/
│       │       │   ├── builders/
│       │       │   │   ├── DeviceBuilder.java
│       │       │   │   └── UserBuilder.java
│       │       │   ├── validators/
│       │       │   │   └── annotation/
│       │       │   ├── DeviceDetailsDTO.java
│       │       │   ├── DeviceDTO.java
│       │       │   ├── DeviceUserMappingDTO.java
│       │       │   ├── SyncEvent.java
│       │       │   ├── UserDetailsDTO.java
│       │       │   └── UserDTO.java
│       │       ├── entities/
│       │       │   ├── Device.java
│       │       │   ├── DeviceUserMapping.java
│       │       │   └── User.java
│       │       ├── handlers/
│       │       │   └── exceptions/model/
│       │       │       ├── CustomException.java
│       │       │       ├── ExceptionHandlerResponseDTO.java
│       │       │       └── ResourceNotFoundException.java
│       │       │   └── RestExceptionHandler.java
│       │       ├── repositories/
│       │       │   ├── DeviceRepository.java
│       │       │   ├── DeviceUserMappingRepository.java
│       │       │   └── UserRepository.java
│       │       ├── security/
│       │       │   ├── JwtAuthenticationFilter.java
│       │       │   └── JwtUtils.java
│       │       ├── services/
│       │       │   ├── DeviceService.java
│       │       │   ├── SyncConsumer.java
│       │       │   ├── SyncPublisher.java
│       │       │   └── UserService.java
│       │       └── DemoApplication.java
│       └── resources/
│           └── application.properties
├── test/
├── target/
├── Dockerfile
├── .gitignore
├── .gitattributes
└── pom.xml
```

```

authentication/
├── .idea/
├── .mvn/
│   └── wrapper/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/authentication/
│       │       ├── config/
│       │       │   └── RabbitConfig.java
│       │       ├── controller/
│       │       │   └── AuthController.java
│       │       ├── dto/
│       │       │   ├── AuthRequest.java
│       │       │   ├── RegisterDTO.java
│       │       │   └── UserDTO.java
│       │       ├── entities/
│       │       │   ├── Role.java
│       │       │   ├── SyncEvent.java
│       │       │   └── User.java
│       │       ├── repository/
│       │       │   └── UserRepository.java
│       │       ├── security/
│       │       │   ├── CustomUserDetails.java
│       │       │   ├── CustomUserDetailsService.java
│       │       │   ├── JwtUtils.java
│       │       │   └── SecurityConfig.java
│       │       ├── service/
│       │       │   ├── AuthService.java
│       │       │   └── SyncPublisher.java
│       │       └── AuthenticationApplication.java
│       └── resources/
│           ├── static/
│           ├── templates/
│           └── application.properties
├── test/
├── target/
├── Dockerfile
├── HELP.md
├── pom.xml
├── mvnw
├── mvnw.cmd
└── postman_auth.json

```

```

user/
├── .idea/
├── .mvn/
│   └── wrapper/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/demo/
│       │       ├── config/
│       │       │   ├── RabbitConfig.java
│       │       │   └── SecurityConfig.java
│       │       ├── controllers/
│       │       │   └── UserController.java
│       │       ├── dtos/
│       │       │   ├── builders/
│       │       │   │   └── UserBuilder.java
│       │       │   ├── validators/
│       │       │   │   └── annotation/
│       │       │   ├── AgeValidator.java
│       │       │   ├── SyncEvent.java
│       │       │   ├── UserDetailsDTO.java
│       │       │   └── UserDTO.java
│       │       ├── entities/
│       │       │   └── User.java
│       │       ├── handlers/
│       │       │   └── exceptions/model/
│       │       │       ├── CustomException.java
│       │       │       ├── ExceptionHandlerResponseDTO.java
│       │       │       └── ResourceNotFoundException.java
│       │       │   └── RestExceptionHandler.java
│       │       ├── repositories/
│       │       │   └── UserRepository.java
│       │       ├── security/
│       │       │   ├── JwtAuthenticationFilter.java
│       │       │   └── JwtUtils.java
│       │       ├── services/
│       │       │   ├── SyncPublisher.java
│       │       │   ├── UserService.java
│       │       │   └── UserSyncListener.java
│       │       └── DemoApplication.java
│       └── resources/
│           └── application.properties
├── test/
├── target/
├── Dockerfile
├── .gitignore
├── .gitattributes
└── pom.xml
```
monitoring/
├── .idea/
├── .mvn/
│   └── wrapper/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/demo/
│       │       ├── config/
│       │       │   └── RabbitConfig.java
│       │       ├── controllers/
│       │       │   └── MonitoringController.java
│       │       ├── dtos/
│       │       │   ├── ConsumptionPointDTO.java
│       │       │   ├── MeasurementMessage.java
│       │       │   └── SyncEvent.java
│       │       ├── entities/
│       │       │   ├── Device.java
│       │       │   ├── DeviceUserMapping.java
│       │       │   ├── HourlyConsumption.java
│       │       │   ├── HourlyConsumptionId.java
│       │       │   └── User.java
│       │       ├── listeners/
│       │       │   ├── MeasurementConsumer.java
│       │       │   └── SyncConsumer.java
│       │       ├── repositories/
│       │       │   ├── DeviceRepository.java
│       │       │   ├── DeviceUserMappingRepository.java
│       │       │   ├── HourlyConsumptionRepository.java
│       │       │   └── UserRepository.java
│       │       ├── services/
│       │       │   └── MonitoringService.java
│       │       └── DemoApplication.java
│       └── resources/
│           └── application.properties
├── test/
├── target/
├── Dockerfile
├── .gitignore
├── .gitattributes
└── pom.xml


```
load-balancer/
├── .idea/
├── .mvn/
│   └── wrapper/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/demo/
│       │       ├── config/
│       │       │   ├── LBConfig.java
│       │       │   └── RabbitConfig.java
│       │       ├── dtos/
│       │       │   └── MeasurementMessage.java
│       │       ├── service/
│       │       │   └── LoadBalancerService.java
│       │       └── DemoApplication.java
│       └── resources/
│           └── application.properties
├── test/
├── target/
├── Dockerfile
├── .gitignore
└── pom.xml


support/
├── .idea/
├── .mvn/
│   └── wrapper/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/demo/
│       │       ├── config/
│       │       │   └── RestClientConfig.java
│       │       ├── controllers/
│       │       │   └── TicketController.java
│       │       ├── dtos/
│       │       │   ├── ChatMessageDTO.java
│       │       │   └── TicketDTO.java
│       │       ├── entities/
│       │       │   └── SupportTicket.java
│       │       ├── repositories/
│       │       │   └── TicketRepository.java
│       │       ├── services/
│       │       │   ├── AiAssistantService.java
│       │       │   └── SupportService.java
│       │       └── DemoApplication.java
│       └── resources/
│           └── application.properties
├── test/
├── target/
├── Dockerfile
├── .gitignore
└── pom.xml


websocket/
├── .idea/
├── .mvn/
│   └── wrapper/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/demo/
│       │       ├── config/
│       │       │   ├── RabbitConfig.java
│       │       │   └── WebSocketConfig.java
│       │       ├── dtos/
│       │       │   └── OverconsumptionEvent.java
│       │       ├── listeners/
│       │       │   └── RabbitMQToWebSocketBridge.java
│       │       └── DemoApplication.java
│       └── resources/
│           └── application.properties
├── test/
├── target/
├── Dockerfile
├── .gitignore
└── pom.xml
