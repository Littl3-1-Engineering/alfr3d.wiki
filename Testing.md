# Testing

## Running All Tests

```bash
# Install test dependencies
pip install -r tests/requirements.txt

# Run all tests
pytest tests/

# Run with coverage
pytest --cov=services/ tests/
```

## Running Integration Test Suite

The integration test suite runs a separate test MySQL instance (port 3307) to avoid interfering with production data:

```bash
# Run full integration test environment
docker-compose -f tests/docker-compose.yml up
```

## Test Database

- **Host**: localhost
- **Port**: 3307
- **Database**: test_alfr3d_db
- Used by pytest fixtures for clean test isolation

## Running Single Tests

```bash
pytest tests/test_file.py::test_function_name

# Run specific test category
pytest tests/test_api/
pytest tests/test_device/
```

## Test Categories

- **Integration Tests**: Kafka messaging between services (`test_kafka.py`)
- **Database Tests**: MySQL operations and data integrity (`test_mysql.py`)
- **Service Tests**:
  - User service operations (`test_user_service.py`)
  - Device service network scanning (`test_device_service.py`)
  - Environment service data collection (`test_service_environment.py`)
- **Frontend Tests**: Dashboard API endpoints and real-time data updates (`services/service_frontend`)

## Test Fixtures

- `kafka_bootstrap_servers`: Kafka connection configuration
- `mysql_config`: Database connection parameters
- Automatic service startup/teardown for integration tests

## Linting

Run linting across all services:

```bash
./lint.sh
```

This runs `npm run lint` for the frontend service and flake8/black for Python services. Fix issues with:

For frontend:

```bash
cd services/service_frontend && npm run lint -- --fix
```

For Python services:

```bash
black services/service_api/app.py services/service_daemon/alfr3ddaemon.py services/service_daemon/daemon.py services/service_daemon/utils/ services/service_user/app.py services/service_device/app.py services/service_environment/environment.py services/service_environment/weather_util.py
```