# Minikube + Envoy Gateway Networking Primer

## Overview

This document captures the networking architecture, troubleshooting insights, and configuration patterns discovered while setting up Envoy Gateway in a minikube environment with Docker driver.

## Container Runtime Requirements

### Critical Discovery: Podman vs Docker

**Problem**: Envoy Gateway pods failed to start with Podman container runtime
- Pods stuck at 1/2 ready status
- Connection failures to control plane
- CoreDNS unable to reach Kubernetes API server

**Root Cause**: Podman rootless mode has fundamental incompatibilities with Kubernetes networking requirements

**Solution**: Switch to Docker container runtime
```bash
# Install Docker
curl -fsSL https://get.docker.com | bash
sudo usermod -aG docker $USER

# Clean environment
unset DOCKER_HOST  # Remove Podman socket conflicts
minikube delete

# Start with Docker driver
minikube start --driver=docker
```

**Evidence**: After switching to Docker, all components became healthy immediately.

## Network Architecture

### Docker Bridge Network Layout

```
Host System (Linux)
┌───────────────────────────────────────────────────────────────────┐
│                                                                   │
│  Host Network Interface (10.0.0.78/24)                            │
│  ┌─────────────────┐                                              │
│  │ wlp166s0        │                                              │
│  │ (WiFi/Internet) │                                              │
│  └─────────────────┘                                              │
│           │                                                       │
│           │                                                       │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │ Docker Bridge Network: minikube                              │ │
│  │ Network ID: ffe457b36870                                     │ │
│  │ Subnet: 192.168.49.0/24                                      │ │
│  │ Gateway: 192.168.49.1 (Host)                                 │ │
│  │                                                              │ │
│  │  ┌─────────────────────────────────────────────────────────┐ │ │
│  │  │ Bridge Interface: br-ffe457b36870                       │ │ │
│  │  │ IP: 192.168.49.1                                        │ │ │
│  │  └─────────────────────────────────────────────────────────┘ │ │
│  │                           │                                  │ │
│  │                           │ (veth pair)                      │ │
│  │  ┌─────────────────────────────────────────────────────────┐ │ │
│  │  │ Minikube Container                                      │ │ │
│  │  │ IP: 192.168.49.2                                        │ │ │
│  │  │ Image: gcr.io/k8s-minikube/kicbase:v0.0.48              │ │ │
│  │  │                                                         │ │ │
│  │  │ Port Mappings:                                          │ │ │
│  │  │ Host:32771 → Container:8443  (K8s API Server)           │ │ │
│  │  │ Host:32768 → Container:22    (SSH)                      │ │ │
│  │  │ Host:32769 → Container:2376  (Docker Daemon)            │ │ │
│  │  │ Host:32770 → Container:5000  (Registry)                 │ │ │
│  │  │ Host:32772 → Container:32443 (Additional API)           │ │ │
│  │  │                                                         │ │ │
│  │  │ ┌─────────────────────────────────────────────────────┐ │ │ │
│  │  │ │ Kubernetes Cluster (Inside Container)               │ │ │ │
│  │  │ │                                                     │ │ │ │
│  │  │ │ ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │ │ │ │
│  │  │ │ │ Control     │  │ CoreDNS     │  │ Envoy       │   │ │ │ │
│  │  │ │ │ Plane       │  │ Pods        │  │ Gateway     │   │ │ │ │
│  │  │ │ │ Components  │  │             │  │ Pods        │   │ │ │ │
│  │  │ │ └─────────────┘  └─────────────┘  └─────────────┘   │ │ │ │
│  │  │ │                                                     │ │ │ │
│  │  │ │ ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │ │ │ │
│  │  │ │ │ Application │  │ Services    │  │ Netshoot    │   │ │ │ │
│  │  │ │ │ Pods        │  │ (ClusterIP) │  │ Pod         │   │ │ │ │
│  │  │ │ │             │  │             │  │             │   │ │ │ │
│  │  │ │ └─────────────┘  └─────────────┘  └─────────────┘   │ │ │ │
│  │  │ │                                                     │ │ │ │
│  │  │ │ Pod Network: 10.244.0.0/16 (CNI managed)            │ │ │ │
│  │  │ │ Service Network: 10.96.0.0/12                       │ │ │ │
│  │  │ └─────────────────────────────────────────────────────┘ │ │ │
│  │  └─────────────────────────────────────────────────────────┘ │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
```

### Network Evidence

**Bridge Creation**: Docker automatically creates Linux bridge interface when minikube network is established
```bash
$ docker network ls | grep minikube
ffe457b36870   minikube   bridge    local

$ ip addr show br-ffe457b36870
5: br-ffe457b36870: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default 
    inet 192.168.49.1/24 brd 192.168.49.255 scope global br-ffe457b36870
```

**Direct Connectivity**: Services are reachable through bridge network
```bash
# Kubernetes API Server
$ curl -k -I https://192.168.49.2:8443
HTTP/2 403  # (Expected - needs auth, but connectivity confirmed)

# Envoy Gateway NodePort
$ curl -I http://192.168.49.2:31565
HTTP/1.1 404 Not Found  # (Expected - needs proper routing)
```

## LoadBalancer Service Patterns

### Pattern 1: Minikube Tunnel (SSH-based)

**How it works**:
1. **LoadBalancer Controller Function**: Assigns external IPs to service status
2. **SSH Tunnel Function**: Creates connectivity to those IPs

**Evidence**:
```bash
# Without tunnel
$ kubectl get svc -n envoy-gateway-system
NAME                                 TYPE           EXTERNAL-IP   PORT(S)
envoy-default-app-gateway-7e01cf4f   LoadBalancer   <pending>     80:30728/TCP

# With tunnel
$ minikube tunnel --bind-address="127.0.0.1"
$ kubectl get svc -n envoy-gateway-system  
NAME                                 TYPE           EXTERNAL-IP   PORT(S)
envoy-default-app-gateway-7e01cf4f   LoadBalancer   127.0.0.1     80:30728/TCP
```

**SSH Process Evidence**:
```bash
$ ps aux | grep ssh.*127.0.0.1:80
root  264234  ssh -L 127.0.0.1:80:10.108.193.78:80 docker@127.0.0.1 -p 32768
```

**Tunnel Mechanism**: SSH port forwarding from host to cluster internal service IP
- `127.0.0.1:80` (host) → `10.108.193.78:80` (service ClusterIP)
- SSH into minikube container via port 32768
- Requires sudo for privileged ports

### Pattern 2: Direct Bridge Access (NodePort)

**Alternative approach**: Access services directly via bridge network without tunnel

```bash
# Direct NodePort access through bridge
curl -H "Host: api.example.com" http://192.168.49.2:31565/users
```

**Benefits**:
- No tunnel process required
- Direct network path
- More predictable networking

### Pattern 3: Custom LoadBalancer IP (EnvoyProxy Config)

**Configuration**: Specify desired external IP in EnvoyProxy resource
```yaml
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: EnvoyProxy
metadata:
  name: bridge-proxy
  namespace: default
spec:
  provider:
    type: Kubernetes
    kubernetes:
      envoyService:
        type: LoadBalancer
        loadBalancerIP: 192.168.49.10  # Bridge network range
```

**Gateway Reference**:
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: app-gateway
spec:
  gatewayClassName: app-gatewayclass
  infrastructure:
    parametersRef:
      group: gateway.envoyproxy.io
      kind: EnvoyProxy
      name: bridge-proxy
  listeners:
    - name: http
      protocol: HTTP
      port: 80
```

## Access Patterns Comparison

| Method | External IP | Requires Tunnel | Network Path | Use Case |
|--------|-------------|-----------------|--------------|----------|
| minikube tunnel (localhost) | 127.0.0.1 | Yes (SSH) | Host → SSH → Cluster | Local development |
| minikube tunnel (WiFi IP) | 10.0.0.78 | Yes (SSH) | Network → Host → SSH → Cluster | Team sharing |
| Direct NodePort | 192.168.49.2 | No | Host → Bridge → Container | Simple testing |
| Custom LoadBalancer IP | 192.168.49.10 | Depends on controller | Varies | Production-like config |

## Key Insights

### Container Runtime Impact
- **Docker**: Mature networking stack required for Kubernetes service mesh deployments
- **Podman**: Rootless mode incompatible with Kubernetes networking requirements
- **Coexistence**: Docker and Podman can run simultaneously using different sockets

### Networking Layers
1. **Host Network**: Physical/WiFi interface (10.0.0.78/24)
2. **Docker Bridge**: Isolated container network (192.168.49.0/24)  
3. **Kubernetes Networks**: Pod CIDR (10.244.0.0/16) + Service CIDR (10.96.0.0/12)
4. **Service Mesh**: Envoy proxy layer for traffic management

### LoadBalancer Controllers
- **Cloud environments**: Real LoadBalancer controllers assign public IPs
- **Minikube tunnel**: Simulates LoadBalancer controller + provides connectivity
- **Custom solutions**: socat, iptables, or other tools can replace tunnel functionality

## Troubleshooting Commands

### Network Connectivity
```bash
# Check bridge network
ip addr show br-ffe457b36870
docker network inspect minikube

# Test direct connectivity
curl -k https://192.168.49.2:8443
curl http://192.168.49.2:<nodeport>

# Check routing
ip route | grep 192.168.49
```

### Service Status
```bash
# LoadBalancer services
kubectl get svc -A -o wide | grep LoadBalancer

# Gateway status
kubectl describe gateway app-gateway
egctl x status all -A

# Pod health
kubectl get pods -n envoy-gateway-system
kubectl logs -n envoy-gateway-system <pod-name>
```

### Tunnel Debugging
```bash
# Check tunnel processes
ps aux | grep -E "(minikube|ssh.*127.0.0.1)"

# Check port bindings
sudo ss -tlnp | grep :80

# Tunnel logs
minikube tunnel --bind-address="127.0.0.1" -v=3
```

## Best Practices

### Development Environment
1. **Use Docker driver** for reliable networking
2. **Start with minikube tunnel** for LoadBalancer services
3. **Consider direct NodePort access** for simpler setups
4. **Document port mappings** for team sharing

### Network Security
1. **Bind to localhost** (127.0.0.1) for local-only access
2. **Use WiFi IP** (10.0.0.78) for network sharing
3. **Consider firewall rules** when exposing services
4. **Avoid exposing to internet** without proper security

### Troubleshooting Approach
1. **Check container runtime** compatibility first
2. **Verify bridge networking** before service debugging
3. **Test direct connectivity** before complex configurations
4. **Use netshoot pod** for in-cluster network testing

## Alternative Solutions

### Port Forwarding Tools
- **socat**: `sudo socat TCP-LISTEN:80,fork TCP:192.168.49.2:31565`
- **iptables**: Kernel-level port redirection
- **nginx/haproxy**: Reverse proxy configuration

### External Exposure
- **Cloudflare Tunnel**: Secure internet exposure
- **ngrok**: Quick public URLs
- **SSH tunnels**: Manual port forwarding

This primer provides the foundation for understanding and troubleshooting Envoy Gateway networking in minikube environments.
