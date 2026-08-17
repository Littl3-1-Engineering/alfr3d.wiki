# ALFR3D

A containerized microservices home automation platform featuring Kafka messaging, MySQL database, Redis caching, FastAPI (Python) backend services, and a modern React frontend with real-time WebSocket dashboard monitoring.

## Screenshot

![ALFR3D Dashboard](../Nexus.png)

## Database Architecture

![Database Architecture](../db_arch.png)

## Features

- **Microservices Architecture**: Modular independent services communicating via Kafka topics
- **Real-Time Dashboard**: Live monitoring with CPU/memory metrics, health status, and animated connection lines via FastAPI native WebSocket (no HTTP polling)
- **Kafka Messaging**: Inter-service communication with topics: `speak`, `user`, `device`, `environment`, `google`, `event-stream`, `situational-awareness`, `integrations`, `personality`
- **Database**: MySQL with comprehensive schema including users, devices, environments, routines, personality traits, calendar events, listening history, and speaker groups
- **Music & Spotify**: Full Spotify OAuth integration with playback control, playlist browsing, device transfer, context-aware recommendations, and whole-home speaker casting
- **Camera Streaming**: RTSP cameras streamed to the browser via an ffmpeg MJPEG proxy or persistent RTSP→HLS pipelines with hls.js playback
- **Routine Automation**: WHEN/IF/THEN recipe engine with time/sunrise/sunset/event triggers, conditions, and actions
- **Situational Awareness**: Registry-based engine producing priority-ordered cards (time, events, travel, gathering music, focus, email, rain advisory, weather, mood)
- **IoT Integrations**: Home Assistant and SmartThings device control with MAC-based linking
- **Google Integrations**: Calendar sync, Gmail notifications, Google Maps travel planning
- **Text-to-Speech**: Coqui TTS XTTS v2 with voice cloning, gTTS fallback, optional LLM (Claude) personality enhancement
- **Theme System**: Centralized theme tokens with three built-in themes and a live picker
- **Security**: Parameterized SQL queries, password hashing, secure API endpoints
- **Testing**: Comprehensive pytest integration tests and Vitest frontend tests
- **Deployment**: Docker Compose for development, Kubernetes manifests for production

## Infrastructure Services

- **Zookeeper**: Kafka coordination and cluster management (port 2181)
- **Kafka**: Message broker (port 9092 internal, 29092 external)
- **MySQL**: Central database (port 3306)
- **Redis**: Cache layer for frequently-accessed data (port 6379)
- **Nginx**: Reverse proxy for frontend and API (port 80)

## Application Services

| Service | Purpose | Network Mode |
|---------|---------|--------------|
| **Service API** | FastAPI REST gateway + WebSocket, IoT control, container monitoring | Default |
| **Service User** | User accounts, authentication, online/offline tracking | Default |
| **Service Device** | Network scanning, IoT device management | Host |
| **Service Environment** | Geolocation, weather/forecast data collection | Default |
| **Service Speak** | Text-to-speech generation, audio management | Default |
| **Service Daemon** | Orchestration, Google integrations, scheduled tasks, situational awareness | Host |
| **Service Frontend** | React web application (port 8000) | Default |

## Ports

- **Kafka**: 9092 (internal), 29092 (external)
- **MySQL**: 3306
- **Test MySQL**: 3307
- **Zookeeper**: 2181
- **Redis**: 6379
- **Service Frontend**: 8000 (via Nginx on 80)
- **Service API**: 5001 (REST + WebSocket)
- **Nginx**: 80

## Getting Started

See [Installation](Installation) for setup instructions and [Development](Development) for development workflow.
