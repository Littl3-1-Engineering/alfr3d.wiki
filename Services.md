# Services

ALFR3D is built using a microservices architecture. Each service is independent and communicates via Kafka topics. All backend services share the `services/common` package (DB pooling, Redis cache, Kafka pooling, integration clients).

## Infrastructure Services

### Zookeeper
- **Port**: 2181
- **Image**: confluentinc/cp-zookeeper:7.4.0
- **Purpose**: Required for Kafka coordination and cluster management

### Kafka
- **Ports**: 9092 (internal), 29092 (external)
- **Image**: confluentinc/cp-kafka:7.4.0
- **Purpose**: Message broker with auto-created topics (`speak`, `user`, `device`, `environment`, `google`, `event-stream`, `situational-awareness`, `integrations`, `personality`)

### MySQL
- **Port**: 3306
- **Image**: mysql:8.0
- **Volume**: mysql_data (persistent storage)
- **Purpose**: Central database with comprehensive schema; slow-query log enabled via `setup/my.cnf`

### Redis
- **Port**: 6379
- **Image**: redis:7-alpine
- **Volume**: redis_data (persistent storage)
- **Purpose**: Cache layer for frequently-accessed data (TTLCache with in-memory fallback)

### Migrate
- **Image**: built from `setup/migrations/Dockerfile`
- **Purpose**: Runs the Alembic migration chain (`0001-0019`) against MySQL on startup

### Nginx
- **Port**: 80 (443 with TLS)
- **Image**: nginx:alpine
- **Purpose**: Reverse proxy routing traffic to frontend and API; WebSocket upgrade for `/ws`; runtime-resolved upstreams to avoid stale-DNS 502s

## Application Services

### Service API

FastAPI REST gateway for frontend communication with native WebSocket support.

| Attribute | Value |
|-----------|-------|
| **Port** | 5001 (REST + WebSocket `/ws`) |
| **Entry Point** | services/service_api/app.py (routers in `routes/`) |
| **Network** | Default |

**Kafka Topics:**
- Consumes: `event-stream`, `situational-awareness`
- Produces: `user`, `device`, `environment`, `speak`, `event-stream`, `integrations`

**Key Functionality:**
- User CRUD operations
- Device management and history
- Weather, environment, and calendar data
- Container health monitoring
- Home Assistant / SmartThings integration
- Routine management
- Personality, quips, and LLM config
- Music/Spotify playback, recommendations, and speaker casting
- RTSP camera streaming (MJPEG proxy + HLS pipelines)
- System administration (network, database, config, service restart)
- Native WebSocket broadcasts (`events`, `situational_awareness`, `users`, `devices`, `iot_devices`, `containers`, `weather`, `environment`, `calendar_events`, `project_tree`)
- Redis caching and orjson serialization

### Service User

Manages user accounts and tracks online/offline status based on device activity.

| Attribute | Value |
|-----------|-------|
| **Entry Point** | services/service_user/app.py |
| **Network** | Default |

**Kafka Topics:**
- Consumes: `user`
- Produces: `speak`, `event-stream`

**Key Functionality:**
- User CRUD operations
- User state tracking (online/offline)
- Welcome message generation for returning users
- Mute status checking (quiet hours)
- Email action handling from routine automation

### Service Device

Network device discovery and IoT device management. Requires host network mode for ARP scanning.

| Attribute | Value |
|-----------|-------|
| **Entry Point** | services/service_device/app.py |
| **Network** | Host (required for ARP scanning) |

**Kafka Topics:**
- Consumes: `device`
- Produces: `user`, `event-stream`

**Key Functionality:**
- LAN scanning via `arp-scan --localnet`
- Device MAC/IP tracking
- Hostname resolution
- Offline device detection (>30 min threshold)
- Home Assistant device sync
- SmartThings device sync

**Commands:**
- `scan_net` - Trigger network scan
- `iot_ha_sync` - Sync with Home Assistant
- `iot_st_sync` - Sync with SmartThings

### Service Environment

Handles geolocation, weather, and forecast data collection.

| Attribute | Value |
|-----------|-------|
| **Entry Point** | services/service_environment/environment.py |
| **Network** | Default |

**Kafka Topics:**
- Consumes: `environment`
- Produces: `speak`, `event-stream`

**Key Functionality:**
- IP-based geolocation (IPStack/DB-IP API with manual override)
- Weather data fetching (OpenWeatherMap API)
- Forecast snapshot (rain probability, temp, conditions) persisted to the `environment` table for the daemon's rain advisory
- Sunrise/sunset routine scheduling (30 min before actual events)
- Timezone-aware time-of-day logic
- Subjective-feel labeling and pressure trends

**Commands:**
- `check location` - Update geolocation
- `check weather` - Fetch weather data
- `check forecast` - Fetch forecast snapshot

### Service Speak

Text-to-speech generation service with multiple TTS engines.

| Attribute | Value |
|-----------|-------|
| **Entry Point** | services/service_speak/app.py |
| **Network** | Default |
| **Volume** | audio_data (shared with API) |

**Kafka Topics:**
- Consumes: `speak`
- Produces: `event-stream`, `personality`

**Key Functionality:**
- TTS generation (Coqui TTS XTTS v2 with voice cloning, gTTS fallback)
- Personality-enhanced responses
- Optional LLM (Anthropic Claude) text rephrasing with daily usage limits
- Audio file management with retention policy (`.mp3` cleanup)
- Quip selection based on personality traits
- Mute-aware processing

**Message Formats:**
- Plain text bytes
- JSON: `{"text": "...", "engine": "Coqui", "speaker": "...", "speaker_wav": "..."}`

### Service Daemon

Core orchestration service handling scheduled tasks, Google integrations, and situational awareness. Requires host network mode.

| Attribute | Value |
|-----------|-------|
| **Entry Point** | services/service_daemon/alfr3ddaemon.py |
| **Network** | Host (required for OAuth) |

**Kafka Topics:**
- Consumes: `integrations`
- Produces: `device`, `environment`, `speak`, `event-stream`, `situational-awareness`, `user`

**Scheduled Tasks:**
| Schedule | Task |
|----------|------|
| Every 15 min | IoT device sync (HA + SmartThings) |
| Every 4 hours | Weather check |
| Every 1 hour | Forecast check |
| Daily at 08:00 | Context-aware Spotify tune playback (`play_tune`) |
| Every 6 hours | Music recommendation pool rebuild |
| Every 60s main loop | Network scan, routine checks, mute check, quips/email, situational-awareness publish |

**Key Functionality:**
- Scheduled routines management (WHEN/IF/THEN engine in `utils/util_routines.py`)
- Registry-based situational awareness (`DISPLAY_RULES` — time, event, travel, music/gathering, focus_needed, email, weather_advisory, weather, mood)
- Event-based travel planning with drive time and fuel-cost estimation (Google Maps Directions)
- Email notifications (Gmail)
- Calendar event tracking
- Music recommendations (Spotify) and gathering detection
- Context-aware scheduled tune playback
- Device network scanning triggers
- Weather and forecast scheduling

### Service Frontend

Modern React web application served on port 8000 behind Nginx.

| Attribute | Value |
|-----------|-------|
| **Port** | 8000 (via Nginx on 80) |
| **Build** | Vite 8 |
| **Network** | Default |

**Tech Stack:**
- React 18, Vite, Tailwind CSS
- WebSocket client (`src/utils/socket.js`) for real-time updates
- React Query for API caching
- React Router DOM, Lucide React icons
- Recharts, Leaflet (react-leaflet), D3
- hls.js (camera streaming), Framer Motion, Lottie React
- React Modal, CryptoJS
- vite-plugin-svgr, gzip/brotli compression

**Key Pages:**
- `Nexus.jsx` - Main dashboard (Core, SituationalAwareness, Residents, EventStream, collapsible panels)
- `Matrix.jsx` - Control matrix (Routines, Personality, Integrations, Customizations, Music, System)
- `Domain.jsx` - Domain management (Blueprint, Personnel, Devices, Environment)

**Key Components:**
- `Core.jsx` - Clock ring with solar/lunar ephemeris and health
- `SituationalAwareness.jsx` - Priority-ordered SA cards
- `WeatherPanel.jsx` / `WeatherIcon.jsx` - Weather display
- `Routines.jsx` - WHEN/IF/THEN recipe builder
- `Personality.jsx` - Personality settings
- `Integrations.jsx` - Google/HA/ST/OpenWeather setup
- `Music.jsx` - Spotify player + visualizer + casting
- `System.jsx` - Network, database, config, services
- `CameraStream.jsx` - HLS camera playback
- `AudioPlayer.jsx` - TTS playback over WebSocket
- `ProjectTreeViz.jsx` - D3 force-directed project visualization
- `ThemeCustomization.jsx` - Live theme picker

## Kafka Topics Summary

| Topic | Producer | Consumer | Purpose |
|-------|----------|----------|---------|
| `speak` | API, User, Environment, Daemon | Speak | TTS requests |
| `user` | API, Device, Daemon | User | User commands / email actions |
| `device` | API, Daemon | Device | Device commands and IoT sync |
| `environment` | Daemon | Environment | Location/weather/forecast checks |
| `google` | Daemon | - | Google API ops |
| `event-stream` | All services | API, Frontend | System events |
| `situational-awareness` | Daemon | API, Frontend | SA dashboard data |
| `integrations` | API | Daemon | Sync commands |
| `personality` | Speak | - | Personality state updates |
