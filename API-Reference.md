# API Reference

This page documents the REST API endpoints provided by the `service_api` service. All endpoints return JSON responses. The base URL is `http://localhost:5001/api` in local development.

## Base URL

- **REST API**: `http://localhost:5001/api`
- **WebSocket**: `ws://localhost:5001/ws` (FastAPI native WebSocket, no Socket.IO)

## Authentication

Currently, no authentication is required for API access. In production, consider adding API keys or JWT tokens.

## Error Handling

Errors return JSON with an `error` key, e.g., `{"error": "Description"}`.

## Endpoints

### Users

#### GET /api/users

Retrieve list of users, optionally filtered by online status.

**Query Parameters:**
- `online` (string): Set to 'true' to return only online users.

**Response:**
```json
[
  {
    "id": 1,
    "name": "Alice",
    "email": "alice@example.com",
    "about_me": "Resident",
    "state": "online",
    "type": "resident",
    "last_online": "2023-01-01T12:00:00"
  }
]
```

#### POST /api/users

Create a new user.

**Request Body:**
```json
{
  "name": "Bob",
  "type": "guest",
  "email": "bob@example.com",
  "about_me": "Guest user"
}
```

**Response:**
```json
{
  "id": 2,
  "name": "Bob",
  "type": "guest"
}
```

#### PUT /api/users/{user_id}

Update an existing user.

**Request Body:** (any subset)
```json
{
  "name": "Bob Updated",
  "email": "bob.updated@example.com"
}
```

**Response:**
```json
{
  "message": "User updated"
}
```

#### DELETE /api/users/{user_id}

Delete a user.

**Response:**
```json
{
  "message": "User deleted"
}
```

### Devices

#### GET /api/devices

Retrieve list of devices.

**Response:**
```json
[
  {
    "id": 1,
    "name": "Living Room Lamp",
    "ip": "192.168.1.100",
    "mac": "00:11:22:33:44:55",
    "state": "online",
    "type": "light",
    "user": "Alice",
    "last_online": "2023-01-01T12:00:00",
    "position": {"x": 100, "y": 200}
  }
]
```

#### POST /api/devices

Create a new device.

**Request Body:**
```json
{
  "name": "New Device",
  "type": "sensor",
  "ip": "192.168.1.101",
  "mac": "00:11:22:33:44:56",
  "user": "Bob"
}
```

**Response:**
```json
{
  "id": 2,
  "name": "New Device",
  "type": "sensor"
}
```

#### PUT /api/devices/{device_id}

Update a device.

**Request Body:** (any subset)
```json
{
  "name": "Updated Device",
  "state": "offline"
}
```

**Response:**
```json
{
  "message": "Device updated"
}
```

#### DELETE /api/devices/{device_id}

Delete a device.

**Response:**
```json
{
  "message": "Device deleted"
}
```

#### GET /api/devices/{device_id}/history

Get historical data for a device.

**Response:**
```json
[
  {
    "timestamp": "2023-01-01T12:00:00",
    "name": "Device Name",
    "ip": "192.168.1.100",
    "mac": "00:11:22:33:44:55",
    "state": "online",
    "type": "light",
    "user": "Alice",
    "last_online": "2023-01-01T12:00:00"
  }
]
```

#### GET /api/users/{user_id}/devices

Get devices for a specific user.

**Response:** Array of device objects (same as GET /api/devices)

### Containers

#### GET /api/containers

Retrieve Docker container metrics.

**Response:**
```json
[
  {
    "name": "alfr3d-service-api-1",
    "cpu": 5.2,
    "mem": 45.1,
    "disk": 20.0,
    "errors": 0
  }
]
```

### Events

#### GET /api/events

Retrieve recent events from Kafka.

**Response:**
```json
[
  {
    "timestamp": "2023-01-01T12:00:00",
    "service": "device",
    "message": "Device connected"
  }
]
```

### Situational Awareness

#### GET /api/situational-awareness

Retrieve recent situational awareness data.

**Response:**
```json
{
  "timestamp": "2023-01-01T12:00:00",
  "data": "..."
}
```

### Environment/Weather

#### GET /api/weather

Retrieve weather data.

**Response:**
```json
{
  "city": "New York",
  "state": "NY",
  "country": "US",
  "low": 10,
  "high": 20,
  "description": "Sunny",
  "sunrise": "2023-01-01T06:00:00",
  "sunset": "2023-01-01T18:00:00",
  "humidity": 60
}
```

#### GET /api/environment

Retrieve full environment data.

**Response:**
```json
{
  "id": 1,
  "name": "home",
  "latitude": 40.7128,
  "longitude": -74.0060,
  "city": "New York",
  "state": "NY",
  "country": "US",
  "ip": "192.168.1.1",
  "temp_min": 10,
  "temp_max": 20,
  "description": "Sunny",
  "sunrise": "2023-01-01T06:00:00",
  "sunset": "2023-01-01T18:00:00",
  "pressure": 1013,
  "humidity": 60,
  "manual_override": false,
  "manual_location_override": false,
  "subjective_feel": "Comfortable"
}
```

#### PUT /api/environment

Update environment settings.

**Request Body:** (any subset of fields like latitude, longitude, city, etc.)

**Response:**
```json
{
  "message": "Environment updated",
  "manual_location_override": true
}
```

#### POST /api/environment/reset

Reset environment to auto-detect.

**Response:**
```json
{
  "message": "Environment reset to auto-detect"
}
```

### Quips

#### GET /api/quips

Retrieve list of quips.

**Response:**
```json
[
  {
    "id": 1,
    "type": "greeting",
    "quips": "Hello there!"
  }
]
```

#### POST /api/quips

Create a new quip.

**Request Body:**
```json
{
  "type": "joke",
  "quips": "Why did the computer go to therapy?"
}
```

**Response:**
```json
{
  "id": 2,
  "type": "joke",
  "quips": "Why did the computer go to therapy?"
}
```

#### PUT /api/quips/{quip_id}

Update a quip.

**Request Body:**
```json
{
  "type": "joke",
  "quips": "Updated joke."
}
```

**Response:**
```json
{
  "id": 2,
  "type": "joke",
  "quips": "Updated joke."
}
```

#### DELETE /api/quips/{quip_id}

Delete a quip.

**Response:**
```json
{
  "message": "Quip deleted"
}
```

### Routines

#### GET /api/routines

Retrieve list of routines.

**Response:**
```json
[
  {
    "id": 1,
    "name": "Morning Wake Up",
    "time": "07:00",
    "enabled": true,
    "triggered": false,
    "recurrence": "daily",
    "actions": [{"type": "speak", "text": "Good morning!"}]
  }
]
```

#### POST /api/routines

Create a new routine.

**Request Body:**
```json
{
  "name": "Evening Lights",
  "time": "18:00",
  "enabled": true,
  "recurrence": "daily",
  "actions": [{"type": "light", "device": "Living Room", "state": "on"}]
}
```

**Response:**
```json
{
  "id": 2,
  "name": "Evening Lights",
  "time": "18:00",
  "enabled": true
}
```

#### PUT /api/routines/{routine_id}

Update a routine.

**Request Body:** (any subset)
```json
{
  "enabled": false,
  "time": "19:00"
}
```

**Response:**
```json
{
  "message": "Routine updated"
}
```

#### DELETE /api/routines/{routine_id}

Delete a routine.

**Response:**
```json
{
  "message": "Routine deleted"
}
```

#### POST /api/routines/{routine_id}/run

Manually trigger a routine.

**Response:**
```json
{
  "message": "Routine triggered"
}
```

### Personality

#### GET /api/personality

Get personality settings.

**Response:**
```json
{
  "name": "ALFR3D",
  "type": "sarcastic",
  "sarcasm": 0.7,
  "formality": 0.5,
  "warmth": 0.8,
  "patience": 0.6
}
```

#### PUT /api/personality

Update personality settings.

**Request Body:** (any subset)
```json
{
  "sarcasm": 0.8,
  "warmth": 0.9
}
```

**Response:**
```json
{
  "message": "Personality updated"
}
```

#### GET /api/personality/presets

Get available personality presets.

**Response:**
```json
[
  {"name": "Sarcastic", "sarcasm": 0.9, "formality": 0.5},
  {"name": "Professional", "sarcasm": 0.2, "formality": 0.9}
]
```

#### POST /api/personality/apply-preset

Apply a personality preset.

**Request Body:**
```json
{
  "name": "Professional"
}
```

**Response:**
```json
{
  "message": "Preset applied"
}
```

#### GET /api/personality/context

Get mood context.

**Response:**
```json
{
  "repeat_count": 0,
  "hour": 14,
  "weather": "sunny",
  "mood": "neutral"
}
```

#### PUT /api/personality/context

Update mood context.

**Request Body:**
```json
{
  "mood": "happy",
  "repeat_count": 1
}
```

**Response:**
```json
{
  "message": "Context updated"
}
```

#### GET /api/personality/llm-config

Get LLM configuration.

**Response:**
```json
{
  "provider": "anthropic",
  "model": "claude-3-sonnet",
  "daily_limit": 100,
  "usage_today": 45
}
```

#### PUT /api/personality/llm-config

Update LLM configuration.

**Request Body:**
```json
{
  "model": "claude-3-opus",
  "daily_limit": 200
}
```

**Response:**
```json
{
  "message": "LLM config updated"
}
```

### Calendar

#### GET /api/calendar/events

Retrieve calendar events.

**Query Parameters:**
- `days` (int): Number of days to look ahead (default: 7)

**Response:**
```json
[
  {
    "id": 1,
    "title": "Team Meeting",
    "start_time": "2023-01-01T10:00:00",
    "end_time": "2023-01-01T11:00:00",
    "address": "Office",
    "notes": "Q1 planning"
  }
]
```

### Integrations

#### GET /api/integrations/status

Check integration sync status.

**Response:**
```json
{
  "google": true,
  "calendar": "synced",
  "gmail": "synced"
}
```

#### POST /api/integrations/calendar/sync

Trigger calendar integration sync.

**Response:**
```json
{
  "message": "Calendar sync triggered"
}
```

#### POST /api/integrations/gmail/sync

Trigger Gmail integration sync.

**Response:**
```json
{
  "message": "Gmail sync triggered"
}
```

### IoT - Home Assistant

#### GET /api/iot/ha/status

Check Home Assistant connection status.

**Response:**
```json
{
  "connected": true,
  "url": "http://ha.local:8123"
}
```

#### GET /api/iot/ha/devices

Get Home Assistant devices.

**Response:**
```json
[
  {
    "id": "light.living_room",
    "name": "Living Room Light",
    "type": "light",
    "state": "on"
  }
]
```

#### POST /api/iot/ha/devices/{device_id}/control

Control a Home Assistant device.

**Request Body:**
```json
{
  "action": "toggle",
  "brightness": 80
}
```

**Response:**
```json
{
  "message": "Device controlled"
}
```

#### PUT /api/iot/ha/config

Save Home Assistant configuration.

**Request Body:**
```json
{
  "url": "http://ha.local:8123",
  "token": "long-lived-access-token"
}
```

**Response:**
```json
{
  "message": "Home Assistant config saved"
}
```

### IoT - SmartThings

#### GET /api/iot/st/status

Check SmartThings connection status.

**Response:**
```json
{
  "connected": true
}
```

#### GET /api/iot/st/devices

Get SmartThings devices.

**Response:**
```json
[
  {
    "id": "device-id-123",
    "name": "Smart Plug",
    "type": "switch",
    "state": "on"
  }
]
```

#### POST /api/iot/st/devices/{device_id}/control

Control a SmartThings device.

**Request Body:**
```json
{
  "action": "on"
}
```

**Response:**
```json
{
  "message": "Device controlled"
}
```

#### PUT /api/iot/st/config

Save SmartThings configuration.

**Request Body:**
```json
{
  "pat": "personal-access-token"
}
```

**Response:**
```json
{
  "message": "SmartThings config saved"
}
```

### Unified IoT

#### GET /api/iot/devices

Get all IoT devices from all providers.

**Query Parameters:**
- `linked` (string): Set to 'true' to return only devices linked to a local ALFR3D device.

**Response:**
```json
[
  {
    "id": "ha-light-1",
    "provider": "homeassistant",
    "name": "Living Room Light",
    "type": "light",
    "state": "on"
  }
]
```

#### POST /api/iot/devices/{device_id}/control

Control an IoT device (unified endpoint).

**Request Body:**
```json
{
  "action": "toggle"
}
```

**Response:**
```json
{
  "message": "Device controlled"
}
```

#### PUT /api/iot/devices/{device_id}/link

Link or unlink an IoT device to a local ALFR3D device (used for floorplan positioning and controls).

**Request Body:**
```json
{
  "device_id": 5
}
```

**Response:**
```json
{
  "message": "Device linked"
}
```

#### GET /api/iot/providers

List available IoT providers (homeassistant, smartthings) with status.

#### PUT /api/iot/provider

Set the active IoT provider.

#### GET /api/iot/status

Unified Home Assistant / SmartThings connection status.

#### POST /api/iot/ha/sync / POST /api/iot/st/sync

Trigger an immediate Home Assistant / SmartThings device sync.

### Audio

#### GET /api/audio/{filename}

Serve generated audio files.

**Response:** Audio file (MP3)

### Project Tree

#### GET /api/project-tree

Get project file structure visualization.

**Response:**
```json
{
  "tree": "..."
}
```

#### GET /api/project-tree/expand

Lazy-load expansion of a truncated tree node (path must be under `/project`).

### Health

#### GET /api/health

Get overall service health, version, uptime, and per-container status.

**Response:**
```json
{
  "status": "ok",
  "version": "0.1.0",
  "uptime_seconds": 259200,
  "started_at": "2026-01-01T12:00:00Z",
  "services": [
    {"name": "alfr3d-service-api-1", "uptime_seconds": 259200}
  ]
}
```

### System Management

#### GET /api/system/network

Get hostname, IP, DNS, and gateway info.

#### GET /api/system/database

Get MySQL version and per-table row counts.

#### POST /api/system/database/backup

Dump the database to `/backups/<db>.sql`.

#### GET /api/system/config

Read the environment config file (`/etc/alfr3d/config.json`).

#### PUT /api/system/config

Validate and write the environment config file.

#### GET /api/system/services

List `alfr3d*` containers with running/stopped status.

#### POST /api/system/services/{service_name}/restart

Restart a service container by name.

### Music / Spotify

All playback, device, search, playlist, recommendation, and casting endpoints live under `/api/music/*`. See the project README's [Music & Spotify](https://github.com/armageddion/alfr3d#music--spotify) section for the full list. Highlights:

- `GET /api/music/spotify/status` - Current playback state
- `POST /api/music/spotify/auth` / `GET /api/music/spotify/callback` - OAuth credential setup and callback
- `POST /api/music/spotify/play|pause|next|previous|seek|volume` - Playback control
- `GET /api/music/spotify/devices` / `POST /api/music/spotify/device` - Device listing/transfer
- `GET /api/music/spotify/search` / `playlists` / `queue` - Search and browse
- `GET /api/music/spotify/audio-analysis/{track_id}` - Segment loudness for the visualizer
- `GET /api/music/recommend` - Collaborative-filtering recommendations
- `GET /api/music/recommend/playlist` - Context → real Spotify playlist resolution
- `GET /api/music/recommend/refresh` - Rebuild the recommendation pool
- `POST /api/music/history` - Record listening history
- `GET /api/music/speakers` / `POST /api/music/cast` / `cast/stop` / `cast/volume` / `speakers/groups` - Speaker casting

### Camera Streaming

All camera endpoints live under `/api/stream/*`:

- `GET /api/stream/camera` - MJPEG live stream from RTSP source (ffmpeg proxy)
- `GET /api/stream/camera/config` - Camera source configuration
- `GET /api/stream/camera/snapshot` - Single-frame JPEG snapshot
- `POST /api/stream/hls/start` / `POST /api/stream/hls/stop` / `GET /api/stream/hls/status` - Persistent RTSP→HLS pipeline control
- `GET /api/stream/hls/index.m3u8` / `GET /api/stream/hls/{filename}` - Playlist and segment serving

## WebSocket Events

### Connection

Connect to `ws://<host>:5001/ws` (or via Nginx at `ws://<host>/ws`). It is a server-push-only channel — all connected clients receive all events. Every broadcast is a JSON envelope of the form `{"event": "<name>", "data": <payload>}`.

```javascript
const ws = new WebSocket((window.location.protocol === 'https:' ? 'wss://' : 'ws://') + window.location.host + '/ws');

ws.onmessage = (msg) => {
  const { event, data } = JSON.parse(msg.data);
  if (event === 'events') console.log('New event:', data);
};
```

### Server Events (API → Frontend)

| Event | Cadence/Trigger | Description |
|-------|-----------------|-------------|
| `events` | On each Kafka `event-stream` message | Real-time event stream updates |
| `situational_awareness` | On each Kafka `situational-awareness` message | SA dashboard cards |
| `users` | Every 5s | Online user state |
| `devices` | Every 10s | Device state |
| `iot_devices` | Every 30s + on mutation | IoT device state |
| `containers` | Every 10s | Container CPU/mem metrics |
| `weather` | On request | Weather refresh |
| `environment` | On request | Environment refresh |
| `calendar_events` | Every 5 min | Calendar events |
| `project_tree` | On `/project` change | File system changes |
