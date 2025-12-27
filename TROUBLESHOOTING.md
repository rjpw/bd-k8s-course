# Envoy Gateway Troubleshooting Guide

## Issue: Envoy Gateway Deployment Not Ready in Minikube

### Problem Description
After installing Envoy Gateway and creating Gateway resources, the envoy proxy pods remain in `1/2` ready state and never become fully operational.

### Symptoms
- Envoy proxy pods show `1/2` ready status
- Gateway resource shows `PROGRAMMED: False`
- Envoy container logs show repeated connection failures to control plane:
  ```
  DeltaAggregatedResources gRPC config stream to xds_cluster closed since Xs ago: 14, no healthy upstream{no_healthy_upstream}
  ```
- Startup probe failures on port 19003
- CoreDNS unable to reach Kubernetes API server

### Root Cause Analysis
Through systematic troubleshooting, we identified multiple interconnected issues:

1. **Container Runtime Incompatibility**: Podman (especially rootless mode) has fundamental networking and cgroup compatibility issues with Kubernetes distributions
2. **DNS Resolution Failures**: CoreDNS cannot reach the API server, breaking service discovery
3. **Networking Stack Issues**: Container networking doesn't properly support the complex requirements of Kubernetes

### ❌ Failed Solutions Attempted

#### NodePort Service Configuration
```yaml
# This approach didn't resolve the core issue
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: EnvoyProxy
metadata:
  name: custom-proxy-config
spec:
  provider:
    type: Kubernetes
    kubernetes:
      envoyService:
        type: NodePort
```

#### Minikube Tunnel with Podman
- Started tunnel but LoadBalancer services remained pending
- Core networking issues persisted

#### k3d with Podman
- Failed with `cpuset cgroup (v2)` errors
- API server never started due to container runtime limitations

### ✅ Working Solution: Docker Container Runtime

The fundamental issue was the container runtime. **Docker resolved all networking and compatibility problems.**

#### Installation Steps
```bash
# 1. Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh && sudo sh get-docker.sh

# 2. Add user to docker group
sudo usermod -aG docker $USER

# 3. Activate docker group (or logout/login)
newgrp docker

# 4. Ensure no Podman environment conflicts
unset DOCKER_HOST

# 5. Start minikube with Docker
minikube start --driver=docker --extra-config "apiserver.cors-allowed-origins=[\"http://boot.dev\"]"

# 6. Install Envoy Gateway
kubectl apply --server-side -f https://github.com/envoyproxy/gateway/releases/download/v1.5.1/install.yaml

# 7. Apply application manifests
kubectl apply -f manifest/

# 8. Start minikube tunnel for LoadBalancer support
minikube tunnel
```

### Final Status: ✅ RESOLVED
- **Envoy proxy pods**: `2/2` Ready
- **Gateway status**: `Programmed: True`
- **DNS resolution**: Working properly
- **Service discovery**: Functional
- **LoadBalancer services**: External IPs assigned via minikube tunnel

### Key Learnings

1. **Container Runtime Matters**: Kubernetes distributions require mature container runtimes with full networking support
2. **Podman Limitations**: While excellent for many use cases, Podman (especially rootless) has compatibility issues with complex Kubernetes networking
3. **Docker Advantage**: Docker's mature networking stack and cgroup support make it the preferred choice for Kubernetes development
4. **Minikube Tunnel**: Essential for LoadBalancer services in local development - simulates cloud provider behavior

### Verification Commands
```bash
# Check overall status
egctl x status all -A

# Check pod health
kubectl get pods -n envoy-gateway-system

# Check services
kubectl get svc -n envoy-gateway-system

# Test connectivity
curl -H "Host: synchat.internal" http://127.0.0.1/
```

### Environment Details
- **Platform**: Minikube with Docker driver ✅
- **Envoy Gateway Version**: v1.5.1
- **Kubernetes Version**: v1.34.0
- **Container Runtime**: Docker 29.1.3
- **Installation Method**: YAML manifest from GitHub releases

### Docker vs Podman Coexistence
Docker and Podman can coexist on the same system:
- Use Docker for Kubernetes development
- Continue using Podman for regular container workflows
- Different sockets: `/var/run/docker.sock` vs `/run/user/$UID/podman/podman.sock`
