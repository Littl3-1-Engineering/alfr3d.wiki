# ALFR3D

A containerized microservices project for home automation, featuring Kafka messaging, MySQL database, and Python services. Includes a modern React web frontend with real-time dashboard monitoring and comprehensive user/device management.

## Screenshot

![ALFR3D Dashboard](https://github.com/iamAlfr3dsCreator/alfr3d/blob/main/Nexus.jpg?raw=true)

## Features

- **Microservices Architecture**: Modular services for users, devices, environment, daemon, and frontend.
- **Real-Time Dashboard**: Live monitoring with CPU/memory metrics, health status, and animated connection lines.
- **Messaging**: Kafka-based communication between services with topics: `speak`, `google`, `user`, `device`, `environment`, `event-stream`, `situational-awareness`, `integrations`.
- **Database**: MySQL with optimized, secure queries and comprehensive schema.
- **Security**: Parameterized SQL queries to prevent injection; password hashing; secure API endpoints.
- **Performance**: Optimized DB calls with batch updates, real-time metrics collection, and efficient data fetching.
- **Modern UI**: Dark theme with professional styling, responsive design, and intuitive navigation.
- **Testing**: Comprehensive unit tests, integration tests, and API endpoint testing.
- **Containerization**: Docker Compose for local development; Kubernetes manifests for production deployment.
- **Deployment**: Full Minikube support with ingress configuration and persistent storage.

## Services

- **Zookeeper**: Required for Kafka coordination and cluster management.
- **Kafka**: Message broker with auto-created topics (`speak`, `google`, `user`, `device`, `environment`, `event-stream`, `situational-awareness`, `integrations`) for inter-service communication.
- **MySQL**: Database with comprehensive schema including users, devices, environments, routines, and states.
- **Service Daemon**: Core orchestration service handling voice commands, Google integration, and message routing.
- **Service User**: Manages user accounts, authentication, and online/offline status tracking.
- **Service Device**: Manages IoT devices, performs network scanning with arp-scan, and device state monitoring.
- **Service Environment**: Handles geolocation, weather updates, and environmental data collection.
- **Service API**: REST API gateway providing endpoints for users and container metrics, interfacing with database and Docker.
- **Service Frontend**: Modern React web application with real-time dashboard, user/device management, and control panel.

## Quick Links

- [Installation](Installation)
- [Usage](Usage)
- [Architecture](Architecture)
- [API Reference](API-Reference)
- [Testing](Testing)
- [Deployment](Deployment)
- [Design Philosophy](Design-Philosophy)
- [Contributing](Contributing)