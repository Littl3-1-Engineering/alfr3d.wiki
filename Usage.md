# Usage

## Dashboard Features

The ALFR3D dashboard provides real-time monitoring and control:

### Real-Time Metrics
- **Live CPU/Memory**: Actual system resource usage for all services
- **Health Indicators**: Visual status (🟢 Healthy, 🟡 Warning, 🔴 Unhealthy)
- **Connection Lines**: Animated Kafka topic flows between services
- **Auto-Refresh**: Data updates every 5 seconds

### Management Interface
- **User Management**: Registration, editing, deletion with role-based access
- **Device Control**: Network scanning, device state monitoring
- **Environment Settings**: Location and weather data configuration
- **Routine Automation**: Scheduled task management

### Visual Design
- **Dark Theme**: Professional UI with consistent styling
- **Responsive Layout**: Works on desktop and mobile devices
- **Interactive Elements**: Hover effects and smooth animations
- **Navigation**: Unified nav bar across all pages

## Development Workflow

1. Modify services in `services/` directories
2. Update tests in `tests/` directory
3. Run tests: `pytest tests/`
4. Lint code: `./lint.sh`
5. Rebuild: `docker-compose up --build`