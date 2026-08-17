# Usage

## Dashboard Features

The ALFR3D dashboard provides real-time monitoring and control through a modern React interface.

### Real-Time Metrics
- **Live CPU/Memory**: Actual system resource usage for all services
- **Health Indicators**: Visual status (Healthy, Warning, Unhealthy)
- **Connection Lines**: Animated Kafka topic flows between services
- **WebSocket Push**: All data updates arrive via FastAPI native WebSocket — no HTTP polling

### Management Interface

#### User Management
- Registration, editing, and deletion with role-based access
- Online/offline status based on device activity
- User type assignment (technoking, resident, guest, owner, alfr3d)

#### Device Control
- Network scanning with `arp-scan`
- Device state monitoring and history
- Position tracking for floor plan visualization
- IoT device synchronization (Home Assistant, SmartThings) with MAC-based linking

#### Environment Settings
- Location configuration (manual or auto-detect via IP)
- Weather data display (temperature, humidity, conditions)
- Forecast snapshot (rain probability, forecast temp/conditions)
- Sunrise/sunset times based on location

#### Routine Automation
- WHEN / IF / THEN recipe builder
- Triggers: time, sunrise/sunset, person arrives/leaves, device on/off
- Conditions: person home/away, device state, temperature, mode
- Actions: speak, device control, email, thermostat, lock/cover, Spotify music, speaker cast
- Enable/disable, manual execution, recurrence patterns

#### Personality Configuration
- Personality trait adjustment (sarcasm, formality, warmth, patience)
- Preset personality profiles
- Mood context tracking and LLM configuration (Claude)
- Quip management with semantic categories

#### Google Integrations
- Calendar sync for event tracking
- Gmail integration for notifications
- Google Maps travel planning (leave-by time + fuel cost)
- OAuth token management

#### Spotify Music
- OAuth credential setup and playback control
- Playlist browser and device selector
- Context-aware recommendations (mood/genre/energy)
- Whole-home speaker casting to Home Assistant media players

### Visual Design
- **Theme System**: Centralized tokens with three themes (Cyan/Navy, Amber/Charcoal, Light/Teal) and a live picker
- **Responsive Layout**: Works on desktop and mobile devices
- **Interactive Elements**: Hover effects and smooth animations
- **Navigation**: Unified nav bar across all pages

## Pages

### Nexus (Dashboard)
The main landing page showing:
- ALFR3D Core with 24h clock ring and solar/lunar ephemeris
- Situational Awareness cards (time, events, travel, music, focus, email, rain advisory, weather, mood)
- Weather and meteorological data
- Household members (residents vs. guests online)
- Service integrity bars and container health
- Live event stream
- Project tree visualization and camera stream panels

### Domain (Users & Devices)
- Blueprint floorplan with linked IoT devices
- ControlBlade device controls (lights, climate, locks, covers, fans, media players, sensors)
- Personnel roster and user management
- Device registry with network scanning
- Environment settings

### Matrix (Configuration)
- **Routines Tab**: WHEN/IF/THEN recipe builder
- **Personality Tab**: Configure ALFR3D's voice and behavior
- **Integrations Tab**: Home Assistant, SmartThings, Google, OpenWeather setup
- **Customizations Tab**: Live theme picker
- **Music Tab**: Spotify player with visualizer, playlists, devices, and speaker casting
- **System Tab**: Network, database, config editor, service management

### Event Stream
Real-time log of system events:
- Weather updates
- Device state changes
- User arrivals/departures
- Integration sync status
- Audio/TTS events

### Situational Awareness
Dashboard cards showing:
- Current time and environment conditions
- Upcoming calendar events
- Leave-by travel time and fuel cost (when Google Maps is configured)
- Music recommendations for gatherings (link to resolved Spotify playlist)
- "Call starting soon" focus alerts
- Unread email summaries
- Forward-looking rain advisories
- Ambient day-mood

## Development Workflow

1. Modify services in `services/` directories
2. Update tests in `tests/` directory
3. Run tests: `pytest tests/`
4. Lint code: `./lint.sh`
5. Rebuild: `docker-compose up --build`

## API Access

The REST API is available at `http://localhost:5001/api`. See [API-Reference](API-Reference) for full documentation.

## WebSocket Events

Real-time updates via WebSocket at `ws://localhost:5001/ws`:
```javascript
const ws = new WebSocket('ws://localhost:5001/ws');

// Receive updates
ws.onmessage = (msg) => {
  const { event, data } = JSON.parse(msg.data);
  console.log('New event:', event, data);
};
```
