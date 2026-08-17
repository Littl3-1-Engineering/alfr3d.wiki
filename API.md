# API Reference

## Service API Endpoints

All endpoints are served by `service_api` (FastAPI) at `http://localhost:5001/api`. Real-time data streams over WebSocket at `ws://localhost:5001/ws`.

### Users
- `GET /api/users`: Retrieve users (optional `?online=true`)
- `POST /api/users`: Create a new user
- `PUT /api/users/{user_id}`: Update an existing user
- `DELETE /api/users/{user_id}`: Delete a user
- `GET /api/users-with-devices`: Users with their associated devices

### Devices
- `GET /api/devices`: Retrieve devices
- `POST /api/devices`: Create a new device
- `PUT /api/devices/{device_id}`: Update an existing device
- `DELETE /api/devices/{device_id}`: Delete a device
- `GET /api/devices/{device_id}/history`: Device command history
- `GET /api/device-types`: Device type catalog
- `GET /api/user-types`: User type catalog
- `GET /api/states`: User states catalog
- `GET /api/users/{user_id}/devices`: Devices for a specific user

### Events
- `GET /api/events`: Retrieve recent events
- `GET /api/situational-awareness`: Retrieve situational awareness cards

### Quips
- `GET /api/quips`: Retrieve quips (filterable by `?category=`)
- `POST /api/quips`: Create a new quip
- `PUT /api/quips/{quip_id}`: Update an existing quip
- `DELETE /api/quips/{quip_id}`: Delete a quip

### Weather / Environment
- `GET /api/weather`: Retrieve weather data
- `GET /api/environment`: Retrieve environment data and override status
- `PUT /api/environment`: Update environment data and override mode
- `POST /api/environment/reset`: Reset to automatic detection
- `GET /api/calendar/events`: Retrieve today's calendar events

### Routines
- `GET /api/routines`: List routines
- `POST /api/routines`: Create a routine
- `PUT /api/routines/{routine_id}`: Update a routine
- `DELETE /api/routines/{routine_id}`: Delete a routine
- `POST /api/routines/{routine_id}/run`: Execute a routine now

### Personality
- `GET/PUT /api/personality`: Personality configuration
- `GET /api/personality/presets`, `POST /api/personality/apply-preset`
- `GET/PUT /api/personality/context`
- `GET/PUT /api/personality/llm-config`

### Integrations
- `GET /api/integrations/status`: Check integration sync status
- `POST /api/integrations/calendar/sync`, `POST /api/integrations/gmail/sync`
- `PUT /api/integrations/openweather/config`: Configure OpenWeather

### IoT (Home Assistant / SmartThings)
- `GET /api/iot/status`, `GET /api/iot/providers`, `PUT /api/iot/provider`
- `GET /api/iot/ha/status|devices`, `POST /api/iot/ha/devices/{entity_id}/control`, `PUT /api/iot/ha/config`, `POST /api/iot/ha/sync`
- `GET /api/iot/st/status|devices`, `POST /api/iot/st/devices/{device_id}/control`, `PUT /api/iot/st/config`, `POST /api/iot/st/sync`
- `GET /api/iot/devices` (optional `?linked=true`), `POST /api/iot/devices/{device_id}/control`, `PUT /api/iot/devices/{device_id}/link`

### Music / Spotify
- `GET /api/music/spotify/status|auth|devices|playlists|search|queue|audio-analysis/{track_id}`
- `POST /api/music/spotify/auth|play|pause|next|previous|seek|volume|device|queue/add`
- `GET /api/music/spotify/callback`: OAuth callback
- `GET /api/music/recommend`, `GET /api/music/recommend/playlist`, `GET /api/music/recommend/refresh`
- `POST /api/music/history`: Record listening history
- `GET /api/music/speakers`, `POST /api/music/cast`, `POST /api/music/cast/stop`, `POST /api/music/cast/volume`, `POST /api/music/speakers/groups`

### Camera Streaming
- `GET /api/stream/camera`: MJPEG live stream (ffmpeg proxy)
- `GET /api/stream/camera/config`, `GET /api/stream/camera/snapshot`
- `POST /api/stream/hls/start`, `POST /api/stream/hls/stop`, `GET /api/stream/hls/status`
- `GET /api/stream/hls/index.m3u8`, `GET /api/stream/hls/{filename}`

### System / Health
- `GET /api/health`: Service health, uptime, and version
- `GET /api/containers`: Docker container metrics
- `GET /api/project-tree`, `GET /api/project-tree/expand`: Project structure visualization
- `GET /api/system/network`, `GET /api/system/database`, `POST /api/system/database/backup`
- `GET/PUT /api/system/config`, `GET /api/system/services`, `POST /api/system/services/{name}/restart`

### Audio
- `GET /api/audio/{filename}`: Serve generated audio files

## WebSocket

Connect to `ws://localhost:5001/ws`. Server pushes `{"event": <name>, "data": <payload>}` envelopes.

| Event | Description |
|-------|-------------|
| `events` | Real-time event stream updates |
| `situational_awareness` | SA dashboard cards |
| `users` / `devices` / `iot_devices` | Live state updates |
| `containers` | Container CPU/mem metrics |
| `weather` / `environment` / `calendar_events` | Data refreshes |
| `project_tree` | File system changes |

## Service Frontend Endpoints

- `GET /`: Nexus dashboard (real-time monitoring)
- `GET /domain`: Domain management (blueprint, personnel, devices, environment)
- `GET /matrix`: Matrix control hub (routines, personality, integrations, customizations, music, system)
