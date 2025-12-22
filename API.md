# API Reference

## Service API Endpoints

### Users
- `GET /api/users`: Retrieve online users
- `POST /api/users`: Create a new user
- `PUT /api/users/<user_id>`: Update an existing user
- `DELETE /api/users/<user_id>`: Delete a user

### Devices
- `GET /api/devices`: Retrieve devices
- `POST /api/devices`: Create a new device
- `PUT /api/devices/<device_id>`: Update an existing device
- `DELETE /api/devices/<device_id>`: Delete a device

### Events
- `GET /api/events`: Retrieve recent events

### Quips
- `GET /api/quips`: Retrieve quips
- `POST /api/quips`: Create a new quip
- `PUT /api/quips/<quip_id>`: Update an existing quip
- `DELETE /api/quips/<quip_id>`: Delete a quip

### Weather
- `GET /api/weather`: Retrieve weather data

### Environment
- `GET /api/environment`: Retrieve environment data and override status
- `PUT /api/environment`: Update environment data and override mode
- `POST /api/environment/reset`: Reset to automatic detection

### Situational Awareness
- `GET /api/situational-awareness`: Retrieve situational awareness data

### Audio
- `GET /api/audio/<filename>`: Serve generated audio files

### Integrations
- `GET /api/integrations/status`: Check integration sync status
- `POST /api/integrations/sync/<type>`: Trigger integration sync (e.g., gmail, calendar)

## Service Frontend Endpoints

- `GET /`: Landing page
- `GET /dashboard`: Real-time monitoring dashboard
- `GET /control`: Management interface