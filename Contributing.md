# Contributing

## Getting Started

1. Fork the repository
2. Clone your fork
3. Create a feature branch
4. Make your changes
5. Run tests and linting
6. Submit a pull request

## Development Guidelines

### 1. Modify Services

Edit services in `services/` directories. Each service is independent and communicates via Kafka.

### 2. Update Tests

Add tests for new functionality in `tests/` directory.

### 3. Run Tests

```bash
# Backend tests
pytest tests/

# Frontend tests
cd services/service_frontend && npm test
```

### 4. Lint Code

```bash
# All services
./lint.sh

# Pre-commit hooks (recommended before every commit)
pre-commit run --all-files
```

### 5. Rebuild

```bash
docker-compose up --build
```

## Code Style Guidelines

### Python Backend

- **Imports**: Standard library first, then third-party (pymysql, kafka, fastapi, confluent_kafka)
- **Formatting**: Black with `--line-length=100`, ignore E203,W503
- **JSON**: Use `orjson` module, not standard `json` (imports: `import orjson`)
- **Naming**: snake_case for variables/functions/methods, PascalCase for classes
- **E402 Suppression**: Use `# noqa: E402` for imports that must follow `sys.path.insert()`
- **Error handling**: Try/except with logger.error() and database rollback on failures
- **Types**: No explicit type hints required (follow existing patterns)
- **Comments**: Docstrings for classes/methods, minimal inline comments
- **SQL**: Parameterized queries only, never string concatenation
- **Logging**: Use logger.info/error/warning, stream to stdout for containers
- **Security**: Never commit secrets or keys to repository

### React Frontend

- **Framework**: React 18 with Vite build system
- **Testing**: Vitest with React Testing Library
- **Styling**: Tailwind CSS for all UI components (theme tokens from `src/utils/themes.js`)
- **State management**: Use React hooks (useState, useEffect) and React Query for API caching
- **Routing**: React Router DOM for navigation
- **Icons**: Lucide React icons library
- **Charts**: Recharts for data visualization
- **Maps**: Leaflet with react-leaflet
- **Animations**: Framer Motion and Lottie React

### Service-Specific Lint Targets

| Service | Files |
|---------|-------|
| API | `app.py`, `routes/` |
| Daemon | `alfr3ddaemon.py`, `daemon.py`, `utils/` |
| User | `app.py` |
| Device | `app.py` |
| Environment | `environment.py`, `weather_util.py` |

## API Endpoints

### Service API

All endpoints are prefixed with `/api`:

#### Users
- `GET /api/users` - Retrieve users (optional `?online=true`)
- `POST /api/users` - Create a new user
- `PUT /api/users/<user_id>` - Update an existing user
- `DELETE /api/users/<user_id>` - Delete a user
- `GET /api/users-with-devices` - Users with associated devices

#### Devices
- `GET /api/devices` - Retrieve devices
- `POST /api/devices` - Create a new device
- `PUT /api/devices/<device_id>` - Update a device
- `DELETE /api/devices/<device_id>` - Delete a device
- `GET /api/devices/<device_id>/history` - Get device history
- `GET /api/users/<user_id>/devices` - Get user's devices
- `GET /api/device-types` / `GET /api/user-types` / `GET /api/states` - Lookup catalogs

#### Containers
- `GET /api/containers` - Docker container metrics

#### Health / System
- `GET /api/health` - Service health, uptime, version
- `GET /api/system/network` - Network info
- `GET /api/system/database` - Table counts
- `POST /api/system/database/backup` - Database dump
- `GET/PUT /api/system/config` - Config file editor
- `GET /api/system/services` - Service status
- `POST /api/system/services/<name>/restart` - Restart a service

#### Events
- `GET /api/events` - Recent events
- `GET /api/situational-awareness` - SA dashboard cards

#### Weather/Environment
- `GET /api/weather` - Weather data
- `GET /api/environment` - Full environment data
- `PUT /api/environment` - Update environment
- `POST /api/environment/reset` - Reset to auto-detect
- `GET /api/calendar/events` - Today's calendar events

#### Routines
- `GET /api/routines` - List routines
- `POST /api/routines` - Create routine
- `PUT /api/routines/<routine_id>` - Update routine
- `DELETE /api/routines/<routine_id>` - Delete routine
- `POST /api/routines/<routine_id>/run` - Trigger routine

#### Personality
- `GET/PUT /api/personality` - Get/update personality settings
- `GET /api/personality/presets` - Get presets
- `POST /api/personality/apply-preset` - Apply preset
- `GET/PUT /api/personality/context` - Mood context
- `GET/PUT /api/personality/llm-config` - LLM config

#### Quips
- `GET /api/quips` - List quips (filterable by `?category=`)
- `POST /api/quips` - Create quip
- `PUT /api/quips/<quip_id>` - Update quip
- `DELETE /api/quips/<quip_id>` - Delete quip

#### Integrations
- `GET /api/integrations/status` - Integration status
- `POST /api/integrations/calendar/sync` - Calendar sync
- `POST /api/integrations/gmail/sync` - Gmail sync
- `PUT /api/integrations/openweather/config` - OpenWeather config

#### IoT - Home Assistant
- `GET /api/iot/ha/status` - HA connection status
- `GET /api/iot/ha/devices` - HA devices
- `POST /api/iot/ha/devices/<id>/control` - Control device
- `PUT /api/iot/ha/config` - Save HA config
- `POST /api/iot/ha/sync` - Trigger HA sync

#### IoT - SmartThings
- `GET /api/iot/st/status` - ST connection status
- `GET /api/iot/st/devices` - ST devices
- `POST /api/iot/st/devices/<id>/control` - Control device
- `PUT /api/iot/st/config` - Save ST config
- `POST /api/iot/st/sync` - Trigger ST sync

#### Unified IoT
- `GET /api/iot/devices` - All IoT devices (`?linked=true` filters)
- `POST /api/iot/devices/<id>/control` - Control any device
- `PUT /api/iot/devices/<id>/link` - Link/unlink to local device
- `GET /api/iot/providers` - Available providers
- `PUT /api/iot/provider` - Set active provider

#### Music / Spotify
- `GET/POST /api/music/spotify/*` - OAuth, playback, devices, search, playlists, queue
- `GET /api/music/spotify/audio-analysis/<track_id>` - Visualizer data
- `GET /api/music/recommend` - Recommendations
- `GET /api/music/recommend/playlist` - Contextual playlist resolution
- `POST /api/music/history` - Record listening history
- `POST /api/music/cast` / `cast/stop` / `cast/volume` - Speaker casting
- `GET /api/music/speakers` / `POST /api/music/speakers/groups` - Speaker management

#### Camera Streaming
- `GET /api/stream/camera` - MJPEG stream
- `GET /api/stream/camera/config` / `snapshot` - Config/snapshot
- `POST /api/stream/hls/start` / `stop` / `GET /api/stream/hls/status` - HLS pipeline
- `GET /api/stream/hls/index.m3u8` / `{filename}` - Playlist/segments

#### Project Tree
- `GET /api/project-tree` - Project structure
- `GET /api/project-tree/expand` - Lazy node expansion

#### Audio
- `GET /api/audio/<filename>` - Serve audio files

### Service Frontend

- `GET /` - Nexus dashboard (real-time monitoring)
- `GET /domain` - Domain management
- `GET /matrix` - Matrix control hub

### WebSocket

- `WS /ws` - Real-time events (FastAPI native WebSocket, port 5001)

## Kafka Topics

| Topic | Purpose |
|-------|---------|
| `speak` | Text-to-speech requests |
| `user` | User management commands |
| `device` | Device scanning and IoT sync |
| `environment` | Location and weather checks |
| `google` | Google API operations |
| `event-stream` | System-wide events |
| `situational-awareness` | SA dashboard data |
| `integrations` | Integration sync commands |
| `personality` | Personality state updates |

## Security Guidelines

- Never commit secrets or API keys
- Use environment variables for configuration
- Always use parameterized SQL queries
- Hash passwords before storage
- Validate all user inputs
- Run services with minimal privileges

## Testing Requirements

All new features must include:
1. Unit tests
2. Integration tests (if applicable)
3. Updated documentation

## Commit Guidelines

- Use clear, descriptive commit messages
- Reference issues when applicable
- Keep commits focused and atomic
