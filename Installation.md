# Installation

This guide will help you set up ALFR3D for development and deployment.

## Prerequisites

- Docker and Docker Compose installed
- Git (for cloning the repository)
- Python 3.x (for local development)
- Node.js 24+ (for frontend development)

## Clone the Repository

```bash
git clone https://github.com/your-org/alfr3d.git
cd alfr3d
```

## Environment Setup

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```

2. Update the following environment variables:
   - `MYSQL_USER` and `MYSQL_PSWD` - Database credentials
   - `KAFKA_BOOTSTRAP_SERVERS` - Kafka connection URL
   - `CLIENT_ID` and `CLIENT_SECRET` - Google OAuth credentials
   - `openWeather` - OpenWeatherMap API key (add via config table)
   - `llm_api_key` - Claude API key (add via config table)
   - `STREAM_CAMERA_URL` - RTSP camera source URL (optional, camera endpoints return 503 if unset)

## Database Setup

```bash
docker-compose up -d mysql
docker-compose exec mysql mysql -u root -p${MYSQL_ROOT_PASSWORD} < setup/createTables.sql
```

The `migrate` service then applies the Alembic migration chain (`0001-0019`) against MySQL automatically on `docker-compose up`.

The database schema includes:
- Users and device tables
- Environment and weather settings (including the forecast snapshot columns)
- Routines (WHEN/IF/THEN) and personality configuration
- Calendar events and integrations tokens
- Listening history and speaker groups (music)
- Smarthome devices and device command history (IoT)

## Docker Compose Deployment

### Start All Services

```bash
export DOCKER_BUILDKIT=1
./setup/build_images.sh
docker-compose up --build
```

This builds and starts all containers:
- Zookeeper (port 2181)
- Kafka (ports 9092, 29092)
- MySQL (port 3306)
- Redis (port 6379)
- Migrate (runs Alembic migrations)
- Service API (port 5001 REST + WebSocket)
- Service User
- Service Device (host network mode)
- Service Environment
- Service Speak
- Service Daemon (host network mode)
- Service Frontend (port 8000)
- Nginx (port 80)
- Test MySQL (port 3307)

### Start Without Rebuild

```bash
docker-compose up
```

### Stop Services

```bash
docker-compose down
```

### View Logs

```bash
docker-compose logs -f [service_name]
```

## Ports Reference

| Service | Port(s) |
|---------|---------|
| Nginx | 80 |
| Kafka | 9092 (internal), 29092 (external) |
| MySQL | 3306 |
| Test MySQL | 3307 |
| Zookeeper | 2181 |
| Redis | 6379 |
| Service Frontend | 8000 |
| Service API (REST + WebSocket) | 5001 |

## Access the Application

- **Dashboard**: `http://localhost` (via nginx) or `http://localhost:8000`
- **API Base URL**: `http://localhost:5001/api`
- **WebSocket**: `ws://localhost:5001/ws` (or `ws://localhost/ws` via nginx)

## Kafka Topics

Topics are auto-created on first startup:
- `speak` - Text-to-speech requests
- `user` - User management commands
- `device` - Device scanning and IoT sync
- `environment` - Location, weather, and forecast checks
- `google` - Google API operations
- `event-stream` - System-wide events
- `situational-awareness` - SA dashboard data
- `integrations` - Integration sync commands
- `personality` - Personality state updates

## Service Network Mode

Most services run on the default Docker network. Two services require host network mode:
- **Service Device**: For ARP scanning on the local network
- **Service Daemon**: For OAuth token refresh

## Verify Installation

Check container health:
```bash
docker-compose ps
```

View service logs:
```bash
docker-compose logs -f service-api
```

Access MySQL:
```bash
docker-compose exec mysql mysql -u root -p
```

## Next Steps

- See [Development](Development) for development workflow
- See [Testing](Testing) for running tests
- See [Deployment](Deployment) for production deployment
