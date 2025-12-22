# Installation

This guide will help you set up ALFR3D for development and deployment.

## Prerequisites

- Docker and Docker Compose installed
- Git (for cloning the repository)

## Local Development with Docker Compose

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-org/alfr3d.git
   cd alfr3d
   ```

2. **Environment Setup**:
   Copy `.env.example` to `.env` and update environment variables (DB credentials, Kafka URLs).

3. **Database Setup**:
   ```bash
   docker-compose up mysql -d
   docker-compose exec mysql mysql -u root -p < setup/createTables.sql
   ```

4. **Start All Services**:
   ```bash
   docker-compose up --build
   ```

5. **Access the Application**:
   - Dashboard: `http://localhost:8000`
   - Real-time metrics update every 5 seconds
   - Control panel for user/device management

Note: Service Device runs as a standalone container for network scanning and should be deployed separately on the host machine.

## Ports

- **Kafka**: 9092 (internal), 29092 (external)
- **MySQL**: 3306
- **Zookeeper**: 2181
- **Service Frontend**: 8000
- **Service API**: 5001
- **Service Speak**: 8080
- **Service Daemon**: 8080
- **Service Device**: 8080
- **Service Environment**: 8080
- **Service User**: 8080