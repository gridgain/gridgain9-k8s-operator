# GridGain 9 Kubernetes Operator

This repository contains the Kubernetes Custom Resource Definition (CRD), controller manifests, and example `GridGain9Cluster` resources for running [GridGain 9](https://www.gridgain.com/) on Kubernetes.

## Prerequisites

- A Kubernetes cluster you can administer with `kubectl`.
- **Kubernetes version:** Use a currently supported release. The operator uses `apiextensions.k8s.io/v1` CRDs and **server-side apply**; Kubernetes **1.22+** is recommended.
- **`kubectl`** configured with access to the target cluster.
- **cert-manager CRDs installed:** `resources/controller-resources.yaml` includes webhook TLS resources (`Certificate`, `Issuer`) and admission webhooks. Install cert-manager before applying that bundle.
- **GridGain license:** Most deployments require a license. You can supply it from a Kubernetes Secret or inline in the `GridGain9Cluster` spec (see [Providing a license](#providing-a-license) below).
- **Container registry access:** The default controller image is `gridgain/gridgain9-k8s-operator:0.1.1` on Docker Hub. If you use a private registry or custom image, adjust the Deployment in `resources/controller-resources.yaml` before applying.

## Upgrade and rollback (alpha)

Rolling image upgrades, configuration-driven rolling updates, and rollback (`spec.upgradeConfig`, `spec.rollback`, and related status fields) are **alpha** features. Behavior and APIs may change without a full deprecation cycle; exercise caution in production and validate in staging first. Example manifests: **[examples/upgrade-example.yaml](examples/upgrade-example.yaml)**, **[examples/rollback-example.yaml](examples/rollback-example.yaml)**, **[examples/config-upgrade-example.yaml](examples/config-upgrade-example.yaml)**.

## Install the operator

Apply manifests in this order: CRDs first, then the controller bundle.

### 1. Install the CRD

```bash
kubectl apply --server-side=true -f resources/crd.yaml
```

Using `--server-side=true` avoids large-object client-side apply issues and is the recommended approach for this CRD.

### 2. Install controller resources (RBAC, namespace, Deployment)

Ensure cert-manager is present first:

```bash
kubectl get crd certificates.cert-manager.io issuers.cert-manager.io
```

If those CRDs are missing, install cert-manager and wait for it to become ready before continuing.

```bash
kubectl apply --server-side=true -f resources/controller-resources.yaml
```

This creates the `gridgain9-system` namespace, RBAC, services, webhook configuration, cert-manager resources, and deploys the operator as `gridgain9-controller-manager`.

### Verify the installation

```bash
kubectl get deployment -n gridgain9-system gridgain9-controller-manager
kubectl get pods -n gridgain9-system
kubectl api-resources | grep gridgain
```

You should see `gridgain9clusters` (short name `gg9`) and the controller pod running.

## Deploy a cluster

After the operator is running, create `GridGain9Cluster` objects in your application namespaces. See **[examples/README.md](examples/README.md)** for scenario-based YAML, customization patterns, verification commands, and cleanup.

**Quick start:**

```bash
kubectl apply -f examples/simple.yaml
```

Ensure a license is configured for that manifest (Secret or inline `license.content`—see below).

## Providing a license

The operator accepts a license in either of these ways.

### Option 1: Kubernetes Secret (recommended for production)

Create a Secret that holds your license file (for example `license.conf`), then reference it from the cluster spec:

```bash
kubectl create secret generic gridgain-license \
  --from-file=license.conf=/path/to/your/license.conf
```

In the `GridGain9Cluster` manifest:

```yaml
spec:
  license:
    secretName: gridgain-license
    secretKey: license.conf
```

Use the namespace where the cluster resource runs; the Secret must exist in that namespace.

### Option 2: Inline `license.content` (quick tests, demos)

You can embed the license JSON directly under `spec.license.content` using a YAML block scalar. This matches **[examples/simple.yaml](examples/simple.yaml)**:

```yaml
spec:
  license:
    content: |
      {"edition":"ULTIMATE",...}
```

Replace the placeholder with your full GridGain 9 license JSON (the same payload you would normally put in `license.conf`). Comment out or omit `secretName` / `secretKey` when using `content`.

**Security note:** Inline content is stored in the `GridGain9Cluster` object (and typically in etcd). Prefer a Secret for production so the license is not kept in plain form in the custom resource.

## Troubleshooting

| Symptom | What to check |
|--------|----------------|
| CRD apply fails or is huge / times out | Use server-side apply as shown above; ensure `kubectl` matches your cluster version. |
| Controller pod `CrashLoopBackOff` | `kubectl logs -n gridgain9-system deployment/gridgain9-controller-manager` |
| `GridGain9Cluster` not reconciled | Confirm CRD and controller are installed; check controller logs above. |
| Cluster pods not starting | License misconfigured (missing Secret, wrong `secretKey`, or invalid `license.content`); storage class for PVCs; resource quotas. |
| Permission errors | Ensure `resources/controller-resources.yaml` was applied fully (ClusterRoleBindings, etc.). |
| Apply fails on `cert-manager.io` kinds | Install cert-manager CRDs/controllers first, then re-apply `resources/controller-resources.yaml`. |

**Useful commands**

```bash
# Operator logs
kubectl logs -n gridgain9-system deployment/gridgain9-controller-manager --tail=200

# Webhook and certificate resources
kubectl get certificate,issuer -n gridgain9-system
kubectl get validatingwebhookconfiguration,mutatingwebhookconfiguration | grep gridgain9

# CRD and operator-managed objects
kubectl get crd gridgain9clusters.gridgain-9.gridgain.com
kubectl get gg9 -A

# Describe a cluster resource for events and status
kubectl describe gg9 <cluster-name> -n <namespace>
```

For example-specific checks (topology, metrics services, cleanup), see [examples/README.md](examples/README.md).

## Uninstall

Remove workloads first (`kubectl delete gg9 ...` in each namespace), then remove the operator and CRD if you no longer need them.

```bash
kubectl delete -f resources/controller-resources.yaml
kubectl delete -f resources/crd.yaml
```

**Note:** Deleting the CRD removes the `GridGain9Cluster` API; ensure all custom resources are deleted or finalized first to avoid stuck objects. If you plan to remove cert-manager from the cluster too, delete the operator resources first so webhook and certificate objects are cleaned up in the right order.

## Examples

The **[examples/](examples/)** directory contains ready-to-use manifests (minimal, production, HA, auth/SSL, monitoring, and more). **[examples/README.md](examples/README.md)** lists each file, prerequisites, and how to validate and tear down deployments.
