# Services

ALFR3D is built using a microservices architecture. Below is a detailed description of each service.

## Infrastructure Services

- **Zookeeper**: Required for Kafka coordination and cluster management.

- **Kafka**: Message broker with auto-created topics (`speak`, `user`, `device`, `environment`, `event-stream`, `situational-awareness`, `integrations`) for inter-service communication.

- **MySQL**: Database with comprehensive schema including users, devices, environments, routines, and states.

## Application Services

- **Service Daemon**: Core orchestration service handling voice commands, Google integrations, situational awareness with event-based travel planning and gathering detection, and message routing.

- **Service User**: Manages user accounts, authentication, and online/offline status tracking.

- **Service Device**: Manages IoT devices, performs network scanning with arp-scan, and device state monitoring. Runs as a standalone container on the host machine for direct network access.

- **Service Environment**: Handles geolocation, weather updates, and environmental data collection.

- **Service API**: REST API gateway providing endpoints for users and container metrics, interfacing with database and Docker.

- **Service Frontend**: Modern React web application with real-time dashboard, user/device management, and control panel.

- **Service Speak**: Text-to-speech service generating audio from Kafka messages with real-time notifications.