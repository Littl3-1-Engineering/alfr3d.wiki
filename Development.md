# Development

## Project Structure

```
alfr3d/
├── docker-compose.yml           # Main Docker orchestration
├── nginx.conf                   # Nginx reverse proxy config
├── .env / .env.example          # Environment variables
├── AGENTS.md                    # Agent guidelines
├── setup/
│   ├── createTables.sql         # Database schema
│   ├── migration_*.sql          # Database migrations
│   ├── migrations/              # Alembic migration chain (0001-0019)
│   ├── build_images.sh          # Docker image build script
│   └── authorize_google.py      # Google OAuth setup
├── services/
│   ├── common/                  # Shared package (DB, Redis, Kafka, integrations)
│   ├── service_api/             # FastAPI REST gateway + WebSocket
│   │   └── routes/              # Route modules (users, devices, iot, music, ...)
│   ├── service_user/            # User management
│   ├── service_device/          # Device tracking & network scanning
│   ├── service_environment/     # Location, weather & forecast service
│   ├── service_speak/           # Text-to-Speech service
│   ├── service_daemon/          # Main orchestration daemon
│   └── service_frontend/        # React frontend (Vite)
├── tests/                       # Pytest integration tests
├── k8s/                         # Kubernetes manifests
└── alfr3d.wiki/                # Wiki documentation
```

## Architecture Overview

- **Backend**: FastAPI microservices (service_api) + event-driven workers with Kafka messaging
- **Frontend**: React 18 application with Vite build system
- **Database**: MySQL with comprehensive schema and Alembic migrations
- **Messaging**: Kafka for inter-service communication
- **Cache**: Redis with TTL and in-memory fallback
- **Deployment**: Docker Compose (dev) and Kubernetes (prod)

## Development Workflow

### 1. Modify Services

Edit services in `services/` directories:

| Service | Entry Point |
|---------|------------|
| service_api | `app.py` + routers in `routes/` |
| service_user | `app.py` |
| service_device | `app.py` |
| service_environment | `environment.py` |
| service_speak | `app.py` |
| service_daemon | `alfr3ddaemon.py` |
| service_frontend | React components |

### 2. Update Tests

Add tests in `tests/` directory. Run tests before committing:

```bash
# Backend tests
pytest tests/

# Frontend tests
cd services/service_frontend && npm test
```

### 3. Run Tests

```bash
# All backend tests with coverage
pytest --cov=services/ tests/

# Single test file
pytest tests/test_api/test_users.py

# Frontend tests
cd services/service_frontend && npm test
```

### 4. Lint Code

```bash
# All services
./lint.sh

# Python only
flake8 services/ --max-line-length=100 --ignore=E203,W503,F401

# Python formatting
black services/ --line-length=100

# Frontend only
cd services/service_frontend && npm run lint
```

### 5. Pre-Commit Hooks

Run pre-commit hooks before committing:

```bash
# Install hooks (one-time)
pip install pre-commit
pre-commit install

# Run on staged files
pre-commit run

# Run on all files
pre-commit run --all-files
```

The project uses pre-commit hooks configured in `.pre-commit-config.yaml`:
- **trailing-whitespace**, **end-of-file-fixer**, **check-yaml**, **check-added-large-files**
- **black** (Python formatting, line-length=100)
- **flake8** (Python linting, ignores E203,W503)
- **detect-secrets** (prevents committing secrets)

**Note**: Some imports use `# noqa: E402` because they must come after `sys.path.insert()` for Docker container path resolution. The codebase uses `orjson` instead of standard `json`.

### 6. Rebuild and Restart

```bash
# Rebuild all and start
docker-compose up --build

# Start without rebuild
docker-compose up

# Restart specific service
docker-compose restart service-api
```

## Local Development

### Backend (Python)

For hot-reload during development, some services can run directly:

```bash
# Service API (FastAPI + Uvicorn)
cd services/service_api
uvicorn app:app --reload --host 0.0.0.0 --port 5001

# Service Daemon
cd services/service_daemon
python alfr3ddaemon.py start
```

### Frontend (React)

```bash
cd services/service_frontend

# Development server with hot reload (runs generate:theme first)
npm run dev

# Production build (runs generate:theme first)
npm run build

# Preview production build
npm run preview
```

### Theme System

Theme tokens live in `src/utils/themes.js` (single source of truth). `npm run generate:theme` regenerates `src/utils/themes.css` from them, and is wired into `predev`/`prebuild` so the CSS can never drift from the token source.

## Key Services Configuration

### Database Config Table

Add API keys via the `config` table:

```sql
INSERT INTO config (name, value) VALUES
  ('openWeather', 'your-api-key'),
  ('llm_api_key', 'your-claude-key'),
  ('ha_url', 'http://ha.local:8123'),
  ('ha_token', 'your-ha-token');
```

### Database Migrations

Alembic migrations live in `setup/migrations/versions/` (chain `0001` baseline through `0019` weather forecast). The `migrate` Docker service applies them automatically; run manually with:

```bash
docker-compose exec migrate alembic upgrade head
```

### Kafka Topics

Topics are auto-created by Kafka. Messages use JSON serialization:

```python
producer.produce(
    'speak',
    key='device',
    value=json.dumps({'text': 'Hello!'}).encode('utf-8')
)
```

### Environment Variables

Key variables from `.env`:
- `KAFKA_BOOTSTRAP_SERVERS` - Kafka connection
- `MYSQL_*` - Database credentials
- `ALFR3D_ENV_NAME` - Environment name
- `REDIS_HOST` / `REDIS_PORT` - Redis connection
- `STREAM_CAMERA_URL` - RTSP camera source

## Common Tasks

### Add New API Endpoint

1. Add a route in the appropriate file under `services/service_api/routes/` (or create a new router module)
2. Register the router in `services/service_api/app.py`
3. Add tests in `tests/`
4. Update API-Reference.md

### Add New Kafka Consumer

1. Create consumer in appropriate service
2. Add error handling and logging
3. Add tests in `tests/`

### Add New Frontend Page

1. Create component in `services/service_frontend/src/`
2. Add route handling in `App.jsx`
3. Add tests in `services/service_frontend/src/__tests__/`

## Debugging

### View Service Logs

```bash
docker-compose logs -f service-api
docker-compose logs -f service-device
docker-compose logs -f service-daemon
```

### Access MySQL Directly

```bash
docker-compose exec mysql mysql -u root -p alfr3d_db
```

### Check Kafka Topics

```bash
docker-compose exec kafka kafka-topics --list --bootstrap-server localhost:9092
```

### Run Python with Debug

```bash
uvicorn services.service_api.app:app --reload --port 5001
```
