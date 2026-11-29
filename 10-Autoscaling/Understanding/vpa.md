# Vertical Pod Autoscaler (VPA)

## 1. One-Time VPA Installation in Your kind Cluster

**Recommended learning setup**

**Prerequisite:** Metrics Server must already be installed and working.

### Step 1: Verify Metrics Server

```bash
kubectl top nodes
kubectl top pods -A
```

### Step 2: Download VPA

```bash
git clone https://github.com/kubernetes/autoscaler.git

cd autoscaler/vertical-pod-autoscaler
```

### Step 3: Install VPA

```bash
./hack/vpa-up.sh
```

This installation script creates the required CRDs, RBAC, certificates and controller components.

### Step 4: Verify Installation

```bash
kubectl get pods -n kube-system | grep vpa
```

Expected components:

- `vpa-recommender`
- `vpa-updater`
- `vpa-admission-controller`

Check the CRD:

```bash
kubectl get crd | grep verticalpodautoscalers
```

Check the API resource:

```bash
kubectl api-resources | grep verticalpodautoscaler
```

## 2. Complete VPA YAML

**File:** `vpa.yaml`

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler

metadata:
  name: nginx-vpa
  namespace: default
  labels:
    app: nginx

spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx

  updatePolicy:
    updateMode: "Recreate"
    minReplicas: 2

  resourcePolicy:
    containerPolicies:
      - containerName: nginx
        mode: Auto

        minAllowed:
          cpu: 100m
          memory: 128Mi

        maxAllowed:
          cpu: "2"
          memory: 2Gi

        controlledResources:  # These are the default vaules
          - cpu
          - memory

        controlledValues: RequestsAndLimits  # This is the default value 
```

This example:

- Targets the nginx Deployment.
- Monitors CPU and memory.
- Sets minimum and maximum resource recommendations.
- Automatically applies recommendations using Pod recreation.
- Controls both requests and limits.

## 3. Mandatory vs Optional Fields

| Field | Mandatory? | Purpose |
|---|---|---|
| `apiVersion` | Yes | VPA API version |
| `kind` | Yes | `VerticalPodAutoscaler` |
| `metadata` | Yes | Resource metadata |
| `metadata.name` | Yes | VPA name |
| `metadata.namespace` | No | Namespace |
| `spec` | Yes | VPA configuration |
| `spec.targetRef` | Yes | Identifies the workload |
| `targetRef.apiVersion` | Yes | Workload API version |
| `targetRef.kind` | Yes | Deployment, StatefulSet, etc. |
| `targetRef.name` | Yes | Workload name |
| `updatePolicy` | No | Controls when recommendations are applied |
| `resourcePolicy` | No | Controls resource recommendation boundaries |

## 4. `updatePolicy` – Update Modes

This controls how VPA applies resource recommendations.

```yaml
updatePolicy:
  updateMode: "Recreate"
  minReplicas: 2
```

| Option | Behaviour |
|---|---|
| `Off` | Only generates recommendations; does not change Pods. |
| `Initial` | Applies recommendations when Pods are created. |
| `Recreate` | Updates resources by evicting and recreating Pods. |
| `InPlaceOrRecreate` | Attempts in-place updates, falling back to recreation. |
| `InPlace` | Attempts in-place updates without eviction; requires feature support and configuration. |

**Version note from the supplied notes:** `Auto` is deprecated in VPA 1.4.0; prefer `Recreate` or `InPlaceOrRecreate`.

### Example 1: Recommendation Only

```yaml
updatePolicy:
  updateMode: "Off"
```

### Example 2: Apply Recommendations During Pod Creation

```yaml
updatePolicy:
  updateMode: "Initial"
```

### Example 3: Automatically Recreate Pods

```yaml
updatePolicy:
  updateMode: "Recreate"
```

### Example 4: Try In-Place Update First

```yaml
updatePolicy:
  updateMode: "InPlaceOrRecreate"
```

### Example 5: In-Place Only

```yaml
updatePolicy:
  updateMode: "InPlace"
```

## 5. `resourcePolicy` – Important Options

This controls which resources VPA manages and the boundaries of its recommendations.

```yaml
resourcePolicy:
  containerPolicies:
    - containerName: nginx
      mode: Auto
      minAllowed:
        cpu: 100m
        memory: 128Mi
      maxAllowed:
        cpu: "2"
        memory: 2Gi
      controlledResources:
        - cpu
        - memory
      controlledValues: RequestsAndLimits
```

### A. `containerName`

Identifies the container to which the policy applies.

| Value | Meaning |
|---|---|
| `nginx` | Applies to the nginx container |
| `backend` | Applies to the backend container |
| `*` | Default policy for containers without their own policy |

Example:

```yaml
containerPolicies:
  - containerName: "*"
```

### B. `mode`

Controls whether VPA manages the specified container.

| Option | Meaning |
|---|---|
| `Auto` | VPA manages the container |
| `Off` | VPA does not automatically manage that container |

Example:

```yaml
containerPolicies:
  - containerName: nginx
    mode: Off
```

### C. `minAllowed`

Defines the minimum resource recommendation.

```yaml
minAllowed:
  cpu: 100m
  memory: 128Mi
```

| Resource | Example | Meaning |
|---|---|---|
| CPU | `100m` | 0.1 CPU core |
| CPU | `500m` | 0.5 CPU core |
| Memory | `128Mi` | 128 MiB |
| Memory | `512Mi` | 512 MiB |

### D. `maxAllowed`

Defines the maximum resource recommendation.

```yaml
maxAllowed:
  cpu: "2"
  memory: 2Gi
```

VPA will keep its recommendations within the configured minimum and maximum boundaries, subject to cluster and admission constraints.

### E. `controlledResources`

Defines which resources VPA should manage.

| Value | Meaning |
|---|---|
| `cpu` | Manage CPU |
| `memory` | Manage memory |
| `[cpu, memory]` | Manage both |

Example: Manage only memory.

```yaml
controlledResources:
  - memory
```

### F. `controlledValues`

Defines whether VPA manages requests, limits or both.

| Option | Meaning |
|---|---|
| `RequestsAndLimits` | Manages requests and limits |
| `RequestsOnly` | Manages requests; leaves limits unchanged |

Example:

```yaml
controlledValues: RequestsOnly
```

The default is `RequestsAndLimits`.
