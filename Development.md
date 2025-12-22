# Development

## Architecture Overview

- **Backend**: Flask-based microservices with Kafka messaging and REST API gateway
- **Frontend**: React application with real-time updates
- **Database**: MySQL with comprehensive schema
- **Deployment**: Docker Compose (dev) and Kubernetes (prod)

## Key Improvements

- **Real-Time Data**: Dashboard shows live metrics instead of static data
- **Security**: Parameterized SQL queries, secure API endpoints
- **Performance**: Optimized DB calls, efficient data fetching
- **UI/UX**: Modern dark theme, responsive design
- **Testing**: Comprehensive test coverage for all components
- **Deployment**: Full Kubernetes support with Minikube

## Development Workflow

1. Modify services in `services/` directories
2. Update tests in `tests/` directory
3. Run tests: `pytest tests/`
4. Lint code: `./lint.sh`
5. Rebuild: `docker-compose up --build`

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