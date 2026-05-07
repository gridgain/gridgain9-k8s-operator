# GridGain9 Operator Examples

This directory contains various example configurations for deploying GridGain 9 clusters using the Kubernetes operator.

**Upgrade and rollback:** Examples that use `upgradeConfig`, manual `rollback`, or configuration upgrades exercise functionality that is **alpha** in the operator. See the **[Upgrade and rollback (alpha)](../README.md#upgrade-and-rollback-alpha)** note in the repository README.

## Quick Reference Table

| Example | Replicas | Persistence | Use Case |
|---------|----------|-------------|----------|
| minimal-no-license.yaml | 1 | No | Quick testing, validation |
| simple.yaml | 3 | Yes (20Gi) | Getting started, basic deployments |
| development.yaml | 1 | No | Local development, fast iteration |
| production.yaml | 3 | Yes (100Gi) | Production deployments |
| high-availability.yaml | 5 | Yes (50Gi) | Mission-critical workloads |
| custom-config.yaml | 3 | Yes (30Gi) | Advanced tuning |
| auth-ssl.yaml | 3 | Yes (20Gi) | Security (auth + SSL) |
| jmx-monitoring.yaml | 3 | Yes (20Gi) | Monitoring and metrics |
| multi-service.yaml | 3 | Yes (30Gi) | Complex networking |
| compute-optimized.yaml | 3 | Yes (20Gi) | Compute workloads |
| init-sidecar.yaml | 3 | Yes (20Gi) | Custom init/sidecars |
| large-cluster.yaml | 9 | Yes (100Gi) | Large-scale deployments |
| existing-resources.yaml | 3 | Existing PVC | Using pre-existing resources |
| all-features-reference.yaml | 3 | Yes | Complete API reference |
| upgrade-example.yaml | 3 | Yes (20Gi) | Image upgrade (alpha) |
| rollback-example.yaml | 3 | Yes (20Gi) | Manual rollback (alpha) |
| config-upgrade-example.yaml | 3 | Yes (20Gi) | Config-driven upgrade (alpha) |

## Prerequisites

Before deploying any example:

1. **Install cert-manager if needed.** The operator bundle in `resources/controller-resources.yaml` now includes webhook and `cert-manager.io` resources, so a cluster without cert-manager CRDs will reject that manifest.

  ```bash
  kubectl get crd certificates.cert-manager.io issuers.cert-manager.io
  ```

  If those CRDs are missing, install cert-manager before continuing.

2. **Install the operator** (CRD and controller). Follow the steps in the repository **[README.md](../README.md)**.

3. **Configure a license** (required for most examples). Either create a Secret and set `spec.license.secretName` / `secretKey`, or use inline `spec.license.content` as in `simple.yaml`. See **[Providing a license](../README.md#providing-a-license)** in the repository README.

   ```bash
   kubectl create secret generic gridgain-license \
     --from-file=license.conf=/path/to/your/license.conf
   ```

## Examples Overview

### 1. minimal-no-license.yaml
**Best for:** Quick testing and validation

A truly minimal configuration for testing:
- Single replica (no clustering)
- No persistence (ephemeral storage)
- No license required for startup (but needed for initialization)

```bash
kubectl apply -f examples/minimal-no-license.yaml
```

### 2. simple.yaml
**Best for:** Getting started, basic deployments

Basic 3-node cluster with persistence:
- 3 replicas for high availability
- Persistent storage enabled
- License from secret
- Default resource allocations

```bash
kubectl apply -f examples/simple.yaml
```

### 3. development.yaml
**Best for:** Local development and testing

Optimized for development environments:
- Single replica (faster startup)
- No persistence (quick iteration)
- Minimal resources (500m CPU, 2Gi RAM)
- NodePort service for easy local access
- Debug logging enabled
- Fast probe intervals

```bash
kubectl apply -f examples/development.yaml
# Access via NodePort
kubectl get svc dev-cluster-external
```

### 4. production.yaml
**Best for:** Production deployments

Production-ready configuration with:
- 3 replicas with pod anti-affinity
- Persistent storage (100Gi)
- High resource allocations (2-4 CPU, 8-16Gi RAM)
- Pod Disruption Budget (minAvailable: 2)
- Security context (non-root, seccomp)
- Health probes optimized for production
- Prometheus annotations

```bash
kubectl apply -f examples/production.yaml
```

### 5. high-availability.yaml
**Best for:** Mission-critical workloads

Maximum availability configuration:
- 5 replicas across availability zones
- Pod Disruption Budget (minAvailable: 3)
- Topology spread constraints
- Required pod anti-affinity
- Node affinity for database nodes
- High priority class
- Extended graceful shutdown (120s)

```bash
kubectl apply -f examples/high-availability.yaml
```

### 6. custom-config.yaml
**Best for:** Advanced tuning and customization

Demonstrates custom GridGain configuration:
- Custom cluster.conf with authentication and SSL
- Custom gridgain-config.conf with tuned parameters
- SSL certificates mounted from secrets
- JVM tuning for performance
- Advanced network, SQL, and storage settings

```bash
# Create SSL certificate secret first
kubectl create secret generic gridgain-ssl-certs \
  --from-file=keystore.p12=/path/to/keystore.p12 \
  --from-file=truststore.p12=/path/to/truststore.p12

kubectl apply -f examples/auth-ssl.yaml
```

### 7. jmx-monitoring.yaml
**Best for:** Monitoring and observability

JMX metrics enabled with Prometheus integration:
- JMX exporter enabled on port 9404
- Custom JMX rules for memory, GC, and system metrics
- LoadBalancer service for external metrics access
- Prometheus pod annotations
- Custom JVM tuning

```bash
kubectl apply -f examples/jmx-monitoring.yaml
# Access metrics
kubectl get svc jmx-monitoring-cluster-metrics
```

### 8. multi-service.yaml
**Best for:** Complex networking requirements

Multiple service types for different access patterns:
- ClusterIP for internal communication
- LoadBalancer for external REST API
- NodePort for client connections
- Separate management service
- AWS NLB annotations

```bash
kubectl apply -f examples/multi-service.yaml
```

### 9. compute-optimized.yaml
**Best for:** Compute-heavy workloads

Optimized for compute tasks:
- High CPU allocation (8-16 cores)
- Large thread pools (compute: 32, SQL: 16)
- Custom GridGain compute configuration
- JVM tuning for compute workloads
- Node selector for compute nodes

```bash
kubectl apply -f examples/compute-optimized.yaml
```

### 10. init-sidecar.yaml
**Best for:** Custom init logic and sidecars

Demonstrates init containers and sidecars:
- Init container for volume permissions
- Sidecar container for log collection
- Extra volumes and mounts
- Custom resource allocations

```bash
kubectl apply -f examples/init-sidecar.yaml
```

### 11. large-cluster.yaml
**Best for:** Large-scale deployments

Large cluster configuration:
- 9 replicas for scale
- Pod Disruption Budget (minAvailable: 6)
- High resources (4-8 CPU, 16-32Gi RAM)
- Topology spread across zones
- Required node anti-affinity
- Node taints and tolerations
- Fast SSD storage

```bash
kubectl apply -f examples/large-cluster.yaml
```

### 12. existing-resources.yaml
**Best for:** Using pre-existing resources

Using existing Kubernetes resources:
- Existing license secret
- Existing ConfigMaps for configuration
- Existing PVC for storage
- Existing service account
- Custom image registry with pull secrets

```bash
# Create resources first
kubectl create secret generic my-existing-license \
  --from-file=gridgain.license=/path/to/license.conf

kubectl create configmap my-existing-gridgain-config \
  --from-file=node-config.conf=/path/to/gridgain-config.conf

kubectl create pvc my-existing-pvc \
  --storage-class=fast-ssd \
  --request=30Gi

kubectl apply -f examples/existing-resources.yaml
```

## Testing Examples

To verify an example deployment:

```bash
# Check cluster status
kubectl get gg9 <cluster-name>

# Check pods
kubectl get pods -l app.kubernetes.io/instance=<cluster-name>

# Check services
kubectl get svc -l app.kubernetes.io/instance=<cluster-name>

# Check cluster topology
kubectl exec <cluster-name>-0 -- /opt/gridgain9cli/bin/gridgain9 cluster topology physical

# Check cluster status
kubectl exec <cluster-name>-0 -- /opt/gridgain9cli/bin/gridgain9 cluster status
```

## Cleanup

To delete a cluster:

```bash
kubectl delete gg9 <cluster-name>
```

The operator's finalizer ensures graceful shutdown and proper cleanup of all resources.

## Common Customizations

### Storage

```yaml
persistence:
  enabled: true
  size: 50Gi
  storageClassName: fast-ssd  # Use specific storage class
  # existingClaim: my-pvc     # Or use existing PVC
```

### Resources

```yaml
resources:
  requests:
    cpu: 2000m
    memory: 8Gi
  limits:
    cpu: 4000m
    memory: 16Gi
```

### License

```yaml
license:
  # Option 1: From secret
  secretName: gridgain-license
  secretKey: license.conf
  
  # Option 2: Inline content
  # content: |
  #   <license content>
```

### Services

```yaml
services:
  # ClusterIP (internal only)
  - name: internal
    type: ClusterIP
    ports:
      - name: rest
        port: 10300
  
  # LoadBalancer (external access)
  - name: external
    type: LoadBalancer
    ports:
      - name: rest
        port: 10300
  
  # NodePort (fixed port)
  - name: nodeport
    type: NodePort
    ports:
      - name: rest
        port: 10300
        nodePort: 30300
```

## API Reference

### all-features-reference.yaml
**Best for:** Understanding all available configuration options

This file demonstrates EVERY configurable field in the CRD:
- All image options (registry, repository, tag, pull secrets)
- Complete resource specifications
- All persistence options (PVC, existing claims, additional volumes)
- All license configuration methods
- Cluster and GridGain config examples
- JMX monitoring configuration
- Multiple service types with all options
- All probe configurations (liveness, readiness, startup)
- Pod Disruption Budget
- Complete affinity, tolerations, topology spread
- Security contexts (pod and container level)
- StatefulSet update strategies
- Priority class, scheduler, runtime class
- Init containers and sidecars
- Extra volumes and mounts
- Environment variables
- And more...

Use this file as a reference when you need to understand what fields are available and their structure. Most real deployments will use only a subset of these fields.

## Troubleshooting

For installation issues, operator logs, and common failure modes, see the **[Troubleshooting](../README.md#troubleshooting)** section in the repository README.

Quick checklist:
- Ensure the CRD and controller are installed with server-side apply (see repository README)
- If applying `resources/controller-resources.yaml` fails on `cert-manager.io` kinds, install cert-manager first
- Verify the license secret exists where the example expects it
- Check operator logs: `kubectl logs -n gridgain9-system deployment/gridgain9-controller-manager`
- Check GridGain pod logs: `kubectl logs <cluster-name>-0`
- Verify the storage class exists: `kubectl get storageclass`
