# API Reference

This page documents the REST API endpoints provided by the `service_api` service. All endpoints return JSON responses. The base URL is `http://localhost:5001` in local development.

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

#### GET /api/situational-awareness

Retrieve recent situational awareness data.

**Response:**
```json
[
  {
    "timestamp": "2023-01-01T12:00:00",
    "data": "..."
  }
]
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

#### GET /api/users/{user_id}/devices

Get devices for a specific user.

**Response:** Array of device objects (same as GET /api/devices)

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
  "quips": "Why did the computer go to therapy? It had too many bytes of emotional baggage."
}
```

**Response:**
```json
{
  "id": 2,
  "type": "joke",
  "quips": "Why did the computer go to therapy? It had too many bytes of emotional baggage."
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

### Integrations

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

#### GET /api/integrations/status

Check integration status.

**Response:**
```json
{
  "google": true
}
```