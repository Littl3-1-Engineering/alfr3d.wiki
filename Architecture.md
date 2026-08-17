# Architecture

## System Overview

ALFR3D is a home automation platform built with a microservices architecture. The system uses Kafka for inter-service communication, MySQL for persistent storage, Redis for caching, FastAPI (Python) backend services, and a React frontend for user interaction.

## ALFR3D Dashboard

![ALFR3D Dashboard](../Nexus.png)

## Database Architecture

![Database Architecture](../db_arch.png)

## Infrastructure Layer

### Zookeeper
- **Port**: 2181
- **Purpose**: Required for Kafka coordination and cluster management
- **Image**: confluentinc/cp-zookeeper:7.4.0

### Kafka
- **Ports**: 9092 (internal), 29092 (external)
- **Purpose**: Message broker for inter-service communication
- **Image**: confluentinc/cp-kafka:7.4.0
- **Topics**: Auto-created on startup (`speak`, `user`, `device`, `environment`, `google`, `event-stream`, `situational-awareness`, `integrations`, `personality`)

### MySQL
- **Port**: 3306
- **Purpose**: Central database for all services
- **Image**: mysql:8.0
- **Volume**: mysql_data for persistent storage
- **Slow-query log**: `setup/my.cnf` configures `long_query_time = 1` with index-usage logging

### Redis
- **Port**: 6379
- **Purpose**: Cache layer for frequently-accessed data (users, devices, weather, environment, personality, quips, routines)
- **Image**: redis:7-alpine
- **Fallback**: `services/common/cache.py` provides a TTL cache with in-memory fallback when Redis is unreachable

### Migrate
- **Purpose**: Runs the Alembic migration chain (`setup/migrations/versions/0001-0019`) against MySQL on container startup
- **Image**: Built from `setup/migrations/Dockerfile`

### Nginx
- **Port**: 80 (and 443 with TLS certs)
- **Purpose**: Reverse proxy routing traffic to frontend and API
- **Image**: nginx:alpine
- **Config**: `nginx.conf` uses runtime-resolved upstreams (avoids stale-DNS 502s), rate limiting, security headers, and a WebSocket upgrade location for `/ws`

## Kafka Topics

| Topic | Purpose |
|-------|---------|
| `speak` | Text-to-speech requests and audio generation |
| `user` | User management commands |
| `device` | Network scanning and IoT device sync |
| `environment` | Location, weather, and forecast updates |
| `google` | Google API operations (Calendar, Gmail) |
| `event-stream` | System-wide event notifications |
| `situational-awareness` | SA dashboard data |
| `integrations` | Integration sync commands |
| `personality` | Personality state updates |

## Shared Code (`services/common`)

A shared Python package (`alfr3d-common`) imported by every backend service, providing:
- **DB**: Connection pooling via DBUtils (`db_pool.py`), helper lookups and timezone-aware local time (`db_utils.py`)
- **Cache**: Redis-backed `TTLCache` with in-memory fallback (`cache.py`, `redis_client.py`)
- **Kafka**: Producer pooling with orjson serialization (`kafka_pool.py`)
- **Integrations**: Home Assistant (`ha_utils.py`), SmartThings (`st_utils.py`), Spotify (`spotify_utils.py`), speaker casting (`audio_cast.py`)
- **Music**: Collaborative-filtering recommender engine (`recommender_engine.py`)
- **Error handling**: Uniform DB/Kafka/API error helpers (`error_handling.py`)

## Application Services

### Service API (Port 5001 — REST + WebSocket)
FastAPI REST gateway for frontend communication. Handles user/device management, IoT control, container monitoring, music/Spotify, camera streaming, and system administration. Serves native WebSocket updates on `/ws`.

**Key Features:**
- User CRUD operations
- Device management and history
- Weather, environment, and calendar data
- Container health monitoring
- Home Assistant and SmartThings integration
- Routine management
- Personality and quips settings
- Music/Spotify playback, recommendations, and speaker casting
- RTSP camera streaming (MJPEG proxy and HLS pipelines)
- System administration (network, database, config, service restart)
- Native WebSocket for real-time events (`/ws`)
- Redis caching and orjson serialization

### Service User
Manages user accounts, authentication, and online/offline status tracking based on device activity.

**Kafka Topics:**
- Consumes: `user`
- Produces: `speak`, `event-stream`

### Service Device (Host Network Mode)
Performs LAN network scanning with `arp-scan --localnet`, device MAC/IP tracking, and IoT synchronization with Home Assistant and SmartThings.

**Kafka Topics:**
- Consumes: `device`
- Produces: `user`, `event-stream`

### Service Environment
Handles IP-based geolocation (IPStack/DB-IP API) and weather/forecast data (OpenWeatherMap API) with timezone-aware scheduling. Also handles a "check forecast" command that persists a forecast snapshot (rain probability, temp, conditions) for the situational-awareness rain advisory.

**Kafka Topics:**
- Consumes: `environment`
- Produces: `speak`, `event-stream`

### Service Speak
Text-to-speech generation using Coqui TTS XTTS v2 with voice cloning support. Falls back to gTTS. Integrates with Claude (Anthropic) for personality-enhanced text rephrasing.

**Kafka Topics:**
- Consumes: `speak`
- Produces: `event-stream`, `personality`

**Features:**
- Multiple TTS engines with automatic fallback
- Audio file management with retention policy
- Quip selection based on personality traits
- Mute-aware processing
- LLM-driven responses with daily usage limits

### Service Daemon (Host Network Mode)
Core orchestration service handling scheduled tasks, Google integrations, situational awareness, and message routing.

**Kafka Topics:**
- Consumes: `integrations`
- Produces: `device`, `environment`, `speak`, `event-stream`, `situational-awareness`, `user`

**Scheduled Tasks:**
- Every 15 min: IoT device sync (Home Assistant + SmartThings)
- Every 4 hours: Weather check
- Every 1 hour: Forecast check
- Daily at 08:00: Context-aware Spotify tune playback
- Every 6 hours: Music recommendation pool rebuild
- Every 60s main loop: network scan, routine checks, mute check, quips/email, situational-awareness publish

### Service Frontend (Port 8000)
Modern React web application with real-time dashboard (Nexus), device/domain management (Domain), and automation/control hub (Matrix).

**Tech Stack:**
- React 18 with Vite 8
- Tailwind CSS (theme tokens generated from `src/utils/themes.js`)
- React Query (API caching, 5-min stale time)
- WebSocket client (`src/utils/socket.js`) for real-time updates
- React Router DOM
- Lucide React icons
- Recharts
- Leaflet (react-leaflet)
- D3 (project-tree force-directed visualization)
- hls.js (camera streaming)
- Framer Motion and Lottie React
- React Modal
- CryptoJS
- Vite gzip/brotli compression with manual chunk splitting

## Database Schema

### Core Tables
- `user` - User accounts with state tracking
- `device` - Network and IoT devices
- `device_history` - Device state history snapshots
- `environment` - Location, weather, timezone, and forecast snapshot (forecast_* columns)
- `routines` - WHEN/IF/THEN scheduled automation routines (triggers/conditions/actions JSON)
- `personality` - Personality traits configuration
- `context` - Mood context and LLM usage tracking
- `quips` - Sarcastic phrases for personality

### Reference Tables
- `user_types` - User roles (technoking, resident, guest, owner, alfr3d)
- `device_types` - Device categories (expanded for HA/SmartThings domains: light, climate, cover, lock, media_player, sensor, binary_sensor, camera, fan, switch)
- `states` - Online/offline states

### Integration Tables
- `calendar_events` - Google Calendar events
- `integrations_tokens` - OAuth tokens for Google APIs and Spotify
- `smarthome_devices` - Synced Home Assistant / SmartThings devices (with `device_id` FK link and MAC extraction)
- `device_command_history` - Device control command audit log

### Music Tables
- `listening_history` - Played-track log feeding the collaborative-filtering recommender
- `speaker_groups` - Named groups of HA media_player entities for whole-home casting

### System Tables
- `config` - System configuration key-value store (API keys, HA/ST creds, LLM config)

## Communication Patterns

### REST API
JSON responses with proper HTTP status codes. Base URL: `http://localhost:5001/api`

### WebSocket
Real-time events on `/ws` (port 5001, FastAPI native WebSocket — no Socket.IO):
- `events` - Event stream updates
- `situational_awareness` - SA dashboard updates
- `users` / `devices` / `iot_devices` / `containers` - Live state/metrics
- `weather` / `environment` / `calendar_events` - Data refreshes
- `project_tree` - File system changes

### Kafka Messaging
All services use `kafka-python-ng` with orjson/JSON serialization and UTF-8 encoding.

## Deployment Options

- **Development**: Docker Compose with a `migrate` service for Alembic migrations
- **Production**: Kubernetes with ingress configuration (see [Deployment](Deployment))
