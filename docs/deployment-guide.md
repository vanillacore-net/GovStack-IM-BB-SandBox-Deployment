# X-Road Deployment Guide - MetalLB Load Balancing

## Architecture Overview

This deployment uses MetalLB to expose X-Road services through dedicated LoadBalancer IPs, routed through a WireGuard VPN gateway to the public internet.

### Network Flow

```
Internet (DNS)
    ↓
cs.im.assembly.govstack.global → 49.13.243.37 (Gateway)
    ↓ (WireGuard VPN)
10.0.0.100 (MetalLB LoadBalancer IP)
    ↓
X-Road Central Server Pods (bb-im namespace)
```

### Key Components

- **Gateway**: 49.13.243.37 (Public IP with WireGuard VPN)
- **Internal Network**: 10.0.0.0/24 (via WireGuard tunnel)
- **MetalLB IP Pool**: 10.0.0.100-10.0.0.110
- **DNS Configuration**: cs.im.assembly.govstack.global → 49.13.243.37

## Deployment Architecture

### Two-Step Deployment Model

1. **Helm Charts**: Deploy X-Road application components
   - Central Server: `sandbox-xroad-cs`
   - Security Server: `sandbox-xroad-ss`

2. **MetalLB Services**: Create LoadBalancer services for external access
   - Separate YAML files for each service port
   - Services created in same namespace as Helm deployments

### Why Two Steps?

- **Flexibility**: Change service exposure without redeploying applications
- **Maintainability**: Separate concerns (app deployment vs. network exposure)
- **GitOps-Friendly**: Clear separation between application and infrastructure

## Prerequisites

### Infrastructure Requirements

1. **Kubernetes Cluster**: Running cluster with MetalLB installed
2. **WireGuard VPN**: Gateway configured at 49.13.243.37
3. **MetalLB IP Pool**: Configured address pool (10.0.0.100-10.0.0.110)
4. **DNS Records**: Domain names pointing to gateway IP

### Verification

```bash
# Verify MetalLB is running
kubectl get pods -n metallb-system

# Verify IP address pool
kubectl get ipaddresspool -n metallb-system

# Verify WireGuard VPN connectivity
ping 49.13.243.37
```

## Deployment Steps

### Step 1: Deploy BB-IM Central Server (Helm Chart)

```bash
# Navigate to charts directory
cd x-road/sandbox-im-x-road/charts

# Deploy Central Server
helm install bb-im-cs ./sandbox-xroad-cs \
  --namespace bb-im \
  --create-namespace \
  --set global.imagePullSecrets[0]=regcred \
  --set image.repository=docker.io/niis/xroad-central-server \
  --set image.tag=7.5.1 \
  --set persistence.enabled=true \
  --set persistence.size=10Gi

# Verify deployment
kubectl get pods -n bb-im
kubectl logs -n bb-im -l app=xroad-central-server --tail=100
```

### Step 2: Create MetalLB LoadBalancer Services (BB-IM)

```bash
# Navigate to MetalLB services directory
cd metallb-services/bb-im

# Apply all LoadBalancer services
kubectl apply -f xroad-cs-ui-lb.yaml
kubectl apply -f xroad-cs-management-lb.yaml
kubectl apply -f xroad-cs-ocsp-lb.yaml
kubectl apply -f xroad-cs-tsa-lb.yaml
kubectl apply -f xroad-cs-kdc-lb.yaml

# Verify LoadBalancer IPs assigned
kubectl get svc -n bb-im
```

**Expected Output:**
```
NAME                          TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)
xroad-cs-ui-lb                LoadBalancer   10.96.xxx.xxx   10.0.0.100    4000:xxxxx/TCP
xroad-cs-management-lb        LoadBalancer   10.96.xxx.xxx   10.0.0.100    4001:xxxxx/TCP,8888:xxxxx/TCP
xroad-cs-ocsp-lb              LoadBalancer   10.96.xxx.xxx   10.0.0.100    5577:xxxxx/TCP
xroad-cs-tsa-lb               LoadBalancer   10.96.xxx.xxx   10.0.0.100    8899:xxxxx/TCP
xroad-cs-kdc-lb               LoadBalancer   10.96.xxx.xxx   10.0.0.100    88:xxxxx/TCP,749:xxxxx/TCP
```

### Step 3: Deploy BB-IM-SECOND Security Server (Helm Chart)

```bash
# Navigate to charts directory
cd x-road/sandbox-im-x-road/charts

# Deploy Security Server
helm install bb-im-second-ss ./sandbox-xroad-ss \
  --namespace bb-im-second \
  --create-namespace \
  --set global.imagePullSecrets[0]=regcred \
  --set image.repository=docker.io/niis/xroad-security-server \
  --set image.tag=7.5.1 \
  --set persistence.enabled=true \
  --set persistence.size=10Gi \
  --set centralServer.url=https://cs.im.assembly.govstack.global:4001

# Verify deployment
kubectl get pods -n bb-im-second
kubectl logs -n bb-im-second -l app=xroad-security-server --tail=100
```

### Step 4: Create MetalLB LoadBalancer Services (BB-IM-SECOND)

```bash
# Navigate to MetalLB services directory
cd metallb-services/bb-im-second

# Apply all LoadBalancer services
kubectl apply -f xroad-ss-ui-lb.yaml
kubectl apply -f xroad-ss-client-lb.yaml
kubectl apply -f xroad-ss-admin-lb.yaml
kubectl apply -f xroad-ss-messaging-lb.yaml

# Verify LoadBalancer IPs assigned
kubectl get svc -n bb-im-second
```

**Expected Output:**
```
NAME                       TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)
xroad-ss-ui-lb             LoadBalancer   10.96.xxx.xxx   10.0.0.101    4000:xxxxx/TCP
xroad-ss-client-lb         LoadBalancer   10.96.xxx.xxx   10.0.0.101    8080:xxxxx/TCP
xroad-ss-admin-lb          LoadBalancer   10.96.xxx.xxx   10.0.0.101    4001:xxxxx/TCP
xroad-ss-messaging-lb      LoadBalancer   10.96.xxx.xxx   10.0.0.101    5500:xxxxx/TCP,5577:xxxxx/TCP
```

## Service Port Reference

### BB-IM Central Server (10.0.0.100)

| Port | Protocol | Service | Access Method |
|------|----------|---------|---------------|
| 4000 | TCP | Admin UI | https://cs.im.assembly.govstack.global:4000 |
| 4001 | TCP | Management Services | Internal API (Security Servers) |
| 8888 | TCP | Health Check | http://cs.im.assembly.govstack.global:8888/healthz |
| 5577 | TCP | OCSP Responder | http://cs.im.assembly.govstack.global:5577 |
| 8899 | TCP | TSA (Timestamping) | http://cs.im.assembly.govstack.global:8899 |
| 88 | TCP | Kerberos KDC | Internal (Kerberos authentication) |
| 749 | TCP | Kerberos Admin | Internal (Kerberos management) |

### BB-IM-SECOND Security Server (10.0.0.101)

| Port | Protocol | Service | Access Method |
|------|----------|---------|---------------|
| 4000 | TCP | Admin UI | https://ss.im.assembly.govstack.global:4000 |
| 8080 | TCP | Client Proxy (HTTP) | http://ss.im.assembly.govstack.global:8080 |
| 4001 | TCP | Admin Port | Internal management |
| 5500 | TCP | X-Road Messaging | X-Road protocol communication |
| 5577 | TCP | OCSP Response | Certificate validation |

## DNS Configuration

### Required DNS Records

Configure the following A records pointing to the gateway IP:

```
cs.im.assembly.govstack.global    A    49.13.243.37
ss.im.assembly.govstack.global    A    49.13.243.37
```

### Port Forwarding at Gateway

The gateway (49.13.243.37) must forward traffic to MetalLB IPs:

```
# Central Server (10.0.0.100)
49.13.243.37:4000 → 10.0.0.100:4000   (CS Admin UI)
49.13.243.37:4001 → 10.0.0.100:4001   (CS Management)
49.13.243.37:8888 → 10.0.0.100:8888   (CS Health)
49.13.243.37:5577 → 10.0.0.100:5577   (OCSP)
49.13.243.37:8899 → 10.0.0.100:8899   (TSA)

# Security Server (10.0.0.101)
49.13.243.37:14000 → 10.0.0.101:4000  (SS Admin UI, different external port)
49.13.243.37:8080 → 10.0.0.101:8080   (SS Client Proxy)
```

**Note**: Central Server and Security Server both use internal port 4000 for Admin UI. Use different external ports (4000 vs 14000) at the gateway to avoid conflicts.

## Verification Steps

### 1. Verify Pod Status

```bash
# Central Server pods
kubectl get pods -n bb-im
kubectl describe pod -n bb-im <pod-name>

# Security Server pods
kubectl get pods -n bb-im-second
kubectl describe pod -n bb-im-second <pod-name>
```

### 2. Verify LoadBalancer Services

```bash
# Check all LoadBalancer services
kubectl get svc -n bb-im
kubectl get svc -n bb-im-second

# Verify MetalLB IP assignment
kubectl get svc -n bb-im -o wide
kubectl get svc -n bb-im-second -o wide
```

### 3. Test Internal Connectivity

```bash
# Test from within cluster
kubectl run -n bb-im curl-test --image=curlimages/curl -i --tty --rm -- sh

# Inside the pod:
curl -k https://10.0.0.100:4000
curl http://10.0.0.100:8888/healthz
curl http://10.0.0.100:5577
```

### 4. Test External Access

```bash
# From external machine
curl -k https://cs.im.assembly.govstack.global:4000
curl http://cs.im.assembly.govstack.global:8888/healthz
curl -k https://ss.im.assembly.govstack.global:14000
```

### 5. Verify WireGuard VPN

```bash
# Check WireGuard status on gateway
wg show

# Verify routing to 10.0.0.0/24 network
ip route | grep 10.0.0
```

### 6. Check Application Logs

```bash
# Central Server logs
kubectl logs -n bb-im -l app=xroad-central-server --tail=100 -f

# Security Server logs
kubectl logs -n bb-im-second -l app=xroad-security-server --tail=100 -f

# Look for successful startup messages
# Look for connection errors or warnings
```

## Troubleshooting

### LoadBalancer IP Not Assigned

**Symptom**: Service shows `<pending>` for EXTERNAL-IP

**Solutions**:
```bash
# Check MetalLB pods
kubectl get pods -n metallb-system

# Verify IP address pool configuration
kubectl get ipaddresspool -n metallb-system -o yaml

# Check MetalLB speaker logs
kubectl logs -n metallb-system -l component=speaker

# Verify IP pool has available addresses
kubectl get svc --all-namespaces | grep LoadBalancer
```

### Cannot Access Services via DNS

**Symptom**: DNS resolution fails or connection timeouts

**Solutions**:
```bash
# Verify DNS resolution
nslookup cs.im.assembly.govstack.global
dig cs.im.assembly.govstack.global

# Test gateway connectivity
ping 49.13.243.37
telnet 49.13.243.37 4000

# Check WireGuard VPN
wg show
ip route | grep 10.0.0

# Verify port forwarding rules at gateway
iptables -t nat -L -n -v | grep 10.0.0
```

### Pods Failing to Start

**Symptom**: Pods in CrashLoopBackOff or Error state

**Solutions**:
```bash
# Check pod status
kubectl describe pod -n bb-im <pod-name>
kubectl logs -n bb-im <pod-name> --previous

# Common issues:
# - Missing image pull secrets
kubectl get secret regcred -n bb-im

# - Insufficient resources
kubectl describe nodes

# - Persistent volume issues
kubectl get pvc -n bb-im
kubectl describe pvc -n bb-im <pvc-name>
```

### Services Cannot Connect to Central Server

**Symptom**: Security Server cannot register with Central Server

**Solutions**:
```bash
# Verify Central Server is accessible
kubectl run -n bb-im-second curl-test --image=curlimages/curl -i --tty --rm -- sh
curl -k https://cs.im.assembly.govstack.global:4001

# Check network policies
kubectl get networkpolicy -n bb-im
kubectl get networkpolicy -n bb-im-second

# Verify DNS resolution inside cluster
kubectl run -n bb-im-second dnstest --image=busybox -i --tty --rm -- nslookup cs.im.assembly.govstack.global
```

### MetalLB Speaker Issues

**Symptom**: LoadBalancer IPs assigned but not reachable

**Solutions**:
```bash
# Check MetalLB speaker on all nodes
kubectl get pods -n metallb-system -o wide

# Verify speaker logs
kubectl logs -n metallb-system -l component=speaker --all-containers

# Check L2 advertisement configuration
kubectl get l2advertisement -n metallb-system -o yaml

# Verify ARP announcements
kubectl exec -n metallb-system <speaker-pod> -- ip neighbor show
```

### Performance Issues

**Symptom**: Slow response times or timeouts

**Solutions**:
```bash
# Check pod resource usage
kubectl top pods -n bb-im
kubectl top pods -n bb-im-second

# Verify node resources
kubectl top nodes

# Check for throttling
kubectl describe pod -n bb-im <pod-name> | grep -A 10 "Limits\|Requests"

# Review persistent volume performance
kubectl get pvc -n bb-im
kubectl describe pvc -n bb-im <pvc-name>
```

## Monitoring and Maintenance

### Health Checks

```bash
# Central Server health endpoint
curl http://cs.im.assembly.govstack.global:8888/healthz

# Check all service endpoints
kubectl get endpoints -n bb-im
kubectl get endpoints -n bb-im-second
```

### Updating Deployments

```bash
# Update Central Server
helm upgrade bb-im-cs ./sandbox-xroad-cs \
  --namespace bb-im \
  --set image.tag=7.5.2

# Update Security Server
helm upgrade bb-im-second-ss ./sandbox-xroad-ss \
  --namespace bb-im-second \
  --set image.tag=7.5.2

# MetalLB services do not need updates unless ports change
```

### Backup Considerations

```bash
# Backup persistent volume data
kubectl get pvc -n bb-im
kubectl get pvc -n bb-im-second

# Export configurations
helm get values bb-im-cs -n bb-im > bb-im-cs-values.yaml
helm get values bb-im-second-ss -n bb-im-second > bb-im-second-ss-values.yaml

# Backup MetalLB service definitions
kubectl get svc -n bb-im -o yaml > bb-im-services-backup.yaml
kubectl get svc -n bb-im-second -o yaml > bb-im-second-services-backup.yaml
```

## Security Considerations

### Network Security

- All external traffic encrypted via WireGuard VPN
- Internal cluster traffic can use NetworkPolicies for additional isolation
- Admin interfaces (port 4000) should be restricted to authorized IPs

### Certificate Management

```bash
# X-Road uses internal certificates
# Check certificate status in Admin UI at:
# https://cs.im.assembly.govstack.global:4000
# https://ss.im.assembly.govstack.global:14000

# Verify OCSP responder
curl http://cs.im.assembly.govstack.global:5577
```

### Access Control

- Admin UI access requires authentication
- Kerberos ports (88, 749) should not be exposed externally
- Management port (4001) should only be accessible to authorized Security Servers

## Architecture Benefits

### Separation of Concerns

1. **Application Layer** (Helm Charts)
   - Application configuration
   - Resource management
   - Scaling policies

2. **Network Layer** (MetalLB Services)
   - External access
   - Port management
   - Load balancing

### Operational Advantages

- **Independent Updates**: Change service exposure without redeploying apps
- **GitOps-Friendly**: Clear file-based configuration for both layers
- **Troubleshooting**: Separate logs and configurations for each layer
- **Flexibility**: Easy to add/remove external access without touching apps

## References

- **X-Road Documentation**: https://x-road.global/documentation
- **MetalLB Documentation**: https://metallb.universe.tf/
- **WireGuard Documentation**: https://www.wireguard.com/
- **Helm Documentation**: https://helm.sh/docs/

## Support

For issues specific to this deployment:

1. Check pod logs: `kubectl logs -n <namespace> <pod-name>`
2. Verify service status: `kubectl get svc -n <namespace>`
3. Review MetalLB speaker logs: `kubectl logs -n metallb-system -l component=speaker`
4. Check WireGuard VPN connectivity from gateway
5. Verify DNS resolution and port forwarding rules

---

**Document Version**: 1.0
**Last Updated**: 2025-11-20
**Deployment Type**: MetalLB LoadBalancer with WireGuard VPN Gateway
