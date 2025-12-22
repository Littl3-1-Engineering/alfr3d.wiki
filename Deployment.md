# Deployment

ALFR3D supports deployment via Docker Compose for development and Kubernetes for production.

## Docker Compose Deployment

For local development, use the provided `docker-compose.yml`:

```bash
docker-compose up --build
```

## Kubernetes Deployment

The project includes complete Kubernetes manifests for production deployment with Minikube support.

## Prerequisites

- Minikube installed and running
- kubectl configured
- Docker for building images

## Deploy to Minikube

1. **Start Minikube**:
   ```bash
   minikube start --driver=docker
   minikube update-context
   ```

2. **Build and Load Images**:
   ```bash
   # Build all service images
   eval $(minikube docker-env)
   docker build -t alfr3d/service-frontend:latest services/service_frontend
   docker build -t alfr3d/service-api:latest services/service_api
   docker build -t alfr3d/service-daemon:latest services/service_daemon
   docker build -t alfr3d/service-device:latest services/service_device
   docker build -t alfr3d/service-environment:latest services/service_environment
   docker build -t alfr3d/service-user:latest services/service_user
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

## Kubernetes Architecture

- **StatefulSets**: Zookeeper, Kafka, MySQL with persistent storage
- **Deployments**: All ALFR3D microservices with rolling updates
- **Services**: ClusterIP for internal communication, LoadBalancer for frontend
- **ConfigMap**: Centralized environment configuration
- **Ingress**: External access with host-based routing
- **Persistent Volumes**: MySQL data persistence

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