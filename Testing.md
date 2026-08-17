# Testing

ALFR3D uses pytest for backend testing and Vitest for frontend testing.

## Test Dependencies

### Backend Testing
```
pytest==7.4.0
pytest-cov==4.1.0
pytest-docker==3.2.5
pytest-mock==3.12.0
```

### Frontend Testing
```
vitest
@testing-library/react
```

## Running Backend Tests

### All Tests

```bash
pytest tests/
```

### Run with Coverage

```bash
pytest --cov=services/ tests/
```

### Run Single Test

```bash
pytest tests/test_file.py::test_function_name
```

### Run Test Pattern

```bash
pytest -k "test_name_pattern"
```

### Verbose Output

```bash
pytest -v tests/test_file.py
```

## Test Categories

| Category | Path | Description |
|----------|------|-------------|
| API Tests | `tests/test_api_service.py` | FastAPI REST endpoints |
| Daemon Tests | `tests/test_daemon_service.py` | Orchestration, situational awareness, routines, music |
| Device Tests | `tests/test_device_service.py` | Device service operations |
| MySQL Tests | `tests/test_mysql.py` | Database operations |
| Kafka Tests | `tests/test_kafka.py` | Message queue operations |
| User Service | `tests/test_user_service.py` | User management |
| Environment | `tests/test_service_environment.py` | Weather/location/forecast |
| Speak Service | `tests/test_speak_service.py` | TTS engines, Kafka message handling |
| Personality | `tests/test_personality.py` | Speak-service personality logic |

## Integration Test Suite

The integration test suite runs a separate test MySQL instance (port 3307) to avoid interfering with production data.

### Start Integration Tests

```bash
docker-compose -f tests/docker-compose.yml up
```

### Test Database

- **Host**: localhost
- **Port**: 3307
- **Database**: test_alfr3d_db
- **User**: root
- **Password**: testrootpassword

### Pytest Fixtures

Fixtures are defined in `tests/conftest.py`:
- `kafka_bootstrap_servers` - Kafka connection configuration
- `mysql_config` - Database connection parameters
- `frontend_app` / `frontend_client` - FastAPI TestClient for the frontend app
- `apply_database_schema` - Idempotent schema reset/load from `setup/createTables.sql`
- Automatic service startup/teardown

### Pytest Markers

- `integration` - Requires MySQL and/or Kafka; skipped automatically when unavailable
- `fullstack` - Requires the complete docker-compose stack

## Running Frontend Tests

### All Frontend Tests

```bash
cd services/service_frontend
npm test
```

### Single Test

```bash
cd services/service_frontend
npm test -- --testPathPattern=test_name
```

### Watch Mode

```bash
cd services/service_frontend
npm test -- --watch
```

## Linting

### Run All Linters

```bash
./lint.sh
```

### Frontend Linting

```bash
cd services/service_frontend
npm run lint
```

### Python Linting

```bash
flake8 services/ --max-line-length=100 --ignore=E203,W503,F401
```

### Python Formatting

```bash
black services/ --line-length=100
```

### Fix Frontend Lint Issues

```bash
cd services/service_frontend
npm run lint -- --fix
```

## Service-Specific Lint Targets

| Service | Files |
|---------|-------|
| API | `services/service_api/app.py` |
| Daemon | `services/service_daemon/alfr3ddaemon.py`, `services/service_daemon/daemon.py`, `services/service_daemon/utils/` |
| User | `services/service_user/app.py` |
| Device | `services/service_device/app.py` |
| Environment | `services/service_environment/environment.py`, `services/service_environment/weather_util.py` |

## Code Style Guidelines

- **Python Formatting**: Black with `--line-length=100`
- **Python Linting**: Flake8 with `--max-line-length=100 --ignore=E203,W503,F401`
- **Imports**: Standard library first, then third-party
- **Naming**: snake_case for variables/functions, PascalCase for classes
- **SQL**: Parameterized queries only, never string concatenation

## Troubleshooting

### Database Connection Errors
- Check MySQL container is running: `docker-compose ps mysql`
- Verify port 3306 is exposed correctly
- Ensure database exists: `test_alfr3d_db`

### Kafka Connection Issues
- Verify Kafka container is running: `docker-compose ps kafka`
- Check Kafka topics exist: `docker-compose exec kafka kafka-topics --list`

### Test Failures
- Clean up test database: `docker-compose -f tests/docker-compose.yml down -v`
- Rebuild test containers: `docker-compose -f tests/docker-compose.yml up --build`
