# Architecture

## ALFR3D Dashboard

![ALFR3D Dashboard](../Nexus.png)

## Database Architecture

![Database Architecture](../db_arch.png)

## Services

- **Zookeeper**: Required for Kafka coordination and cluster management.
- **Kafka**: Message broker with auto-created topics (`speak`, `user`, `device`, `environment`, `event-stream`, `situational-awareness`, `integrations`) for inter-service communication.
- **MySQL**: Database with comprehensive schema including users, devices, environments, routines, and states.
- **Service Daemon**: Core orchestration service handling voice commands, Google integrations, situational awareness with event-based travel planning and gathering detection, and message routing.
- **Service User**: Manages user accounts, authentication, and online/offline status tracking.
- **Service Device**: Manages IoT devices, performs network scanning with arp-scan, and device state monitoring. Runs as a standalone container on the host machine for direct network access.
- **Service Environment**: Handles geolocation, weather updates, and environmental data collection.
- **Service API**: REST API gateway providing endpoints for users and container metrics, interfacing with database and Docker.
- **Service Frontend**: Modern React web application with real-time dashboard, user/device management, and control panel.
- **Service Speak**: Text-to-speech service generating audio from Kafka messages with real-time notifications.

## Architecture Overview

- **Backend**: Flask-based microservices with Kafka messaging and REST API gateway
- **Frontend**: React application with real-time updates
- **Database**: MySQL with comprehensive schema
- **Deployment**: Docker Compose (dev) and Kubernetes (prod)

## Key Improvements

- **Real-Time Data**: Dashboard shows live metrics instead of static data
- **Security**: Parameterized SQL queries, secure API endpoints
- **Performance**: Optimized DB calls, efficient data fetching
- **UI/UX**: Modern dark theme, responsive design
- **Testing**: Comprehensive test coverage for all components
- **Deployment**: Full Kubernetes support with Minikube