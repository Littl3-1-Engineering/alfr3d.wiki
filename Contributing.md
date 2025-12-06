# Contributing

## Development Guidelines

1. Modify services in `services/` directories
2. Update tests in `tests/` directory
3. Run tests: `pytest tests/`
4. Lint code: `./lint.sh`
5. Rebuild: `docker-compose up --build`

## API Endpoints

- **Service API**:
  - `GET /api/users`: Retrieve online users
  - `GET /api/containers`: Retrieve container health metrics
  - `POST /api/users`: Create a new user
  - `PUT /api/users/<user_id>`: Update an existing user
  - `DELETE /api/users/<user_id>`: Delete a user
  - `GET /api/devices`: Retrieve devices
  - `POST /api/devices`: Create a new device
  - `PUT /api/devices/<device_id>`: Update an existing device
  - `DELETE /api/devices/<device_id>`: Delete a device
  - `GET /api/events`: Retrieve recent events
  - `GET /api/quips`: Retrieve quips
  - `POST /api/quips`: Create a new quip
  - `PUT /api/quips/<quip_id>`: Update an existing quip
  - `DELETE /api/quips/<quip_id>`: Delete a quip
 - `GET /api/weather`: Retrieve weather data
 - `GET /api/environment`: Retrieve environment data and override status
 - `PUT /api/environment`: Update environment data and override mode
 - `POST /api/environment/reset`: Reset to automatic detection
 - `POST /api/integrations/calendar/sync`: Trigger calendar sync
 - `POST /api/integrations/gmail/sync`: Trigger Gmail sync
 - `GET /api/integrations/status`: Check integration status

- **Service Frontend**:
  - `GET /`: Landing page
  - `GET /dashboard`: Real-time monitoring dashboard
  - `GET /control`: Management interface

## Code Style Guidelines

- **Imports**: Standard library first, then third-party (pymysql, kafka, flask)
- **Formatting**: Black with `--max-line-length=100`, ignore E203,W503
- **Naming**: snake_case for variables/functions/methods, PascalCase for classes
- **Error handling**: Try/except with logger.error() and rollback on DB failures
- **Types**: No explicit type hints required
- **Comments**: Docstrings for classes/methods, minimal inline comments
- **SQL**: Parameterized queries only, never string concatenation
- **Logging**: Use logger.info/error/warning, stream to stdout for containers
- **Security**: Never commit secrets or keys to repository