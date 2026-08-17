# Deployment

ALFR3D supports deployment via Docker Compose for development and Kubernetes for production.

## Docker Compose Deployment

For local development, use the provided `docker-compose.yml`:

```bash
docker-compose up --build
```

### Docker Services

| Service | Image | Ports | Network |
|---------|-------|-------|---------|
| zookeeper | confluentinc/cp-zookeeper:7.4.0 | 2181 | Default |
| kafka | confluentinc/cp-kafka:7.4.0 | 9092, 29092 | Default |
| mysql | mysql:8.0 | 3306 | Default |
| redis | redis:7-alpine | 6379 | Default |
| migrate | ./setup/migrations | - | Default |
| service-api | ./services/service_api | 5001 | Default |
| service-user | ./services/service_user | - | Default |
| service-device | ./services/service_device | - | Host |
| service-environment | ./services/service_environment | - | Default |
| service-speak | ./services/service_speak | - | Default |
| service-daemon | ./services/service_daemon | - | Host |
| service-frontend | ./services/service_frontend | 8000 | Default |
| nginx | nginx:alpine | 80, 443 | Default |
| test-mysql | mysql:8.0 | 3307 | Default |

### Named Volumes

- `mysql_data` - MySQL persistent storage
- `redis_data` - Redis persistent storage
- `audio_data` - Shared audio files between API and Speak services

## Kubernetes Deployment

The project includes complete Kubernetes manifests for production deployment with Minikube support.

### Prerequisites

- Minikube installed and running
- kubectl configured
- Docker for building images

### Deploy to Minikube

1. **Start Minikube**:
   ```bash
   minikube start --driver=docker
   minikube update-context
   ```

2. **Build and Load Images**:
   ```bash
   # Build all service images
   ./setup/build_images.sh
   eval $(minikube docker-env)
   docker tag alfr3d/service-frontend:v0.1.5 alfr3d/service-frontend:latest
   docker tag alfr3d/service-api:v0.1.5 alfr3d/service-api:latest
   docker tag alfr3d/service-daemon:v0.1.5 alfr3d/service-daemon:latest
   docker tag alfr3d/service-device:v0.1.5 alfr3d/service-device:latest
   docker tag alfr3d/service-environment:v0.1.5 alfr3d/service-environment:latest
   docker tag alfr3d/service-speak:v0.1.5 alfr3d/service-speak:latest
   docker tag alfr3d/service-user:v0.1.5 alfr3d/service-user:latest
   ```

3. **Deploy to Kubernetes**:
   ```bash
   kubectl apply -f k8s/
   ```

4. **Monitor Deployment**:
   ```bash
   kubectl get pods -w
   kubectl get services
   kubectl get ingress
   ```

5. **Access the Application**:
   ```bash
   # Get service URL
   minikube service service-frontend --url

   # Or configure ingress (add to /etc/hosts)
   echo "$(minikube ip) alfr3d.local" | sudo tee -a /etc/hosts
   # Then visit: http://alfr3d.local
   ```

### Kubernetes Architecture

- **StatefulSets**: Zookeeper, Kafka, MySQL with persistent storage
- **Deployments**: All ALFR3D microservices with rolling updates
- **Services**: ClusterIP for internal communication, LoadBalancer for frontend
- **ConfigMap**: Centralized environment configuration
- **Ingress**: External access with host-based routing (also proxies WebSocket upgrades)
- **Persistent Volumes**: MySQL data persistence

### Network Modes in Kubernetes

- Services requiring host network access (Device, Daemon) use `hostNetwork: true`
- Most services use ClusterIP for internal communication
- Frontend uses LoadBalancer or NodePort for external access

## Production Considerations

### Security
- Use secrets for API keys and passwords
- Enable TLS for external connections
- Implement proper network policies
- Regular security updates

### Monitoring
- Set up health checks for all services
- Configure logging aggregation
- Implement alerting for service failures

### Scaling
- Kafka partition configuration for throughput
- Database connection pooling
- Horizontal pod autoscaling (HPA)

## Troubleshooting

```bash
# Check pod logs
kubectl logs -f deployment/service-frontend

# Debug networking
kubectl exec -it deployment/service-frontend -- /bin/bash

# Check resource usage
kubectl top pods

# Reset deployment
kubectl delete -f k8s/
minikube delete && minikube start
```
