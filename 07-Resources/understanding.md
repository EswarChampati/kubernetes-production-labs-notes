# Kubernetes ResourceQuota and LimitRange — Understanding

# Part 1: ResourceQuota

## 1. What Is ResourceQuota?

ResourceQuota is a Kubernetes object used to restrict the total amount of resources that can be consumed within a namespace.

It helps prevent one team or application from consuming all the available cluster resources.

### ResourceQuota YAML

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: my-resource-quota
  namespace: development

spec:
  hard:
    # Maximum number of Pods allowed in this namespace
    pods: "10"

    # Maximum total CPU requests across all Pods
    requests.cpu: "2"

    # Maximum total memory requests across all Pods
    requests.memory: "4Gi"

    # Maximum total CPU limits across all Pods
    limits.cpu: "4"

    # Maximum total memory limits across all Pods
    limits.memory: "8Gi"

    # Maximum number of PersistentVolumeClaims
    persistentvolumeclaims: "5"

    # Maximum total storage requested
    requests.storage: "20Gi"
```

## 2. Line-by-Line Explanation

| Field | Explanation |
|---|---|
| `apiVersion` | API version used for the ResourceQuota resource. |
| `kind` | Identifies the resource as ResourceQuota. |
| `metadata.name` | Name assigned to the ResourceQuota. |
| `metadata.namespace` | Namespace where the quota is applied. |
| `spec` | Defines the desired quota configuration. |
| `hard` | Defines the maximum allowed resource quota. |

### Explanation of the hard Fields

| Field | Meaning |
|---|---|
| `pods` | Maximum number of Pods allowed in the namespace. |
| `requests.cpu` | Maximum total CPU requests across namespace workloads. |
| `requests.memory` | Maximum total memory requests across namespace workloads. |
| `limits.cpu` | Maximum total CPU limits across namespace workloads. |
| `limits.memory` | Maximum total memory limits across namespace workloads. |
| `persistentvolumeclaims` | Maximum number of PVCs allowed. |
| `requests.storage` | Maximum total storage requested by PVCs. |

## 3. What Are the Other ResourceQuota Options?

| Option | Meaning |
|---|---|
| `hard` | Defines the maximum resource quota. |
| `scopes` | Applies quota to selected Pod categories based on predefined scopes. |
| `scopeSelector` | Selects Pods using scope expressions and matching values. |
| `status` | Displays the used and hard quota. Automatically maintained by Kubernetes. |

**Important:** `status` is not a field that we configure under `spec`. Kubernetes maintains it automatically.

### Example of scopes

```yaml
spec:
  hard:
    pods: "5"
  scopes:
    - BestEffort
```

This quota applies to BestEffort Pods.

Common ResourceQuota scopes:

| Scope | Meaning |
|---|---|
| `BestEffort` | Pods with BestEffort QoS. |
| `NotBestEffort` | Pods that are not BestEffort. |
| `Terminating` | Pods with an active termination deadline. |
| `NotTerminating` | Pods without an active termination deadline. |
| `PriorityClass` | Pods associated with a particular PriorityClass, selected using `scopeSelector`. |

### Example of scopeSelector

```yaml
spec:
  hard:
    pods: "10"

  scopeSelector:
    matchExpressions:
      - scopeName: PriorityClass
        operator: In
        values:
          - high-priority
```

This quota applies to Pods that use the `high-priority` PriorityClass.

---

# Part 2: LimitRange

## 4. What Is LimitRange?

LimitRange is a Kubernetes object used to define default, minimum, and maximum resource values for containers, Pods, or PersistentVolumeClaims within a namespace.

It helps enforce resource constraints when developers create workloads.

### LimitRange YAML

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: my-limit-range
  namespace: development

spec:
  limits:
    # Define resource restrictions for containers
    - type: Container

      # Default resource requests applied when not specified
      defaultRequest:
        cpu: "200m"
        memory: "256Mi"

      # Default resource limits applied when not specified
      default:
        cpu: "500m"
        memory: "512Mi"

      # Minimum resources a container must request
      min:
        cpu: "100m"
        memory: "128Mi"

      # Maximum resources a container can request or limit
      max:
        cpu: "1"
        memory: "1Gi"
```

## 5. Line-by-Line Explanation

| Field | Explanation |
|---|---|
| `apiVersion` | API version used for LimitRange. |
| `kind` | Identifies the resource as LimitRange. |
| `metadata.name` | Name assigned to the LimitRange. |
| `metadata.namespace` | Namespace where the LimitRange is applied. |
| `spec` | Defines the desired LimitRange configuration. |
| `limits` | Contains the resource restrictions. |
| `type` | Specifies which resource the restrictions apply to. |
| `defaultRequest` | Default resource requests applied when the container does not specify requests. |
| `default` | Default resource limits applied when the container does not specify limits. |
| `min` | Minimum allowed resource values. |
| `max` | Maximum allowed resource values. |

## 6. What Is type: Container?

The `type` field specifies which resource the LimitRange rules apply to.

For example:

```yaml
limits:
  - type: Container
```

This means the configured restrictions apply to individual containers inside Pods.

If a Pod contains three containers, the Container LimitRange rules are evaluated separately for each container.

## 7. What Are the Different Types of LimitRange?

There are three supported types:

| Type | Meaning | Example |
|---|---|---|
| `Container` | Applies restrictions to individual containers. | CPU and memory requests and limits. |
| `Pod` | Applies restrictions to the total resources of a Pod. | Maximum total CPU and memory across its containers. |
| `PersistentVolumeClaim` | Applies restrictions to PVC storage requests. | Minimum and maximum storage requests. |

### Example 1: Container

```yaml
spec:
  limits:
    - type: Container
      min:
        cpu: "100m"
        memory: "128Mi"
      max:
        cpu: "2"
        memory: "2Gi"
      defaultRequest:
        cpu: "250m"
        memory: "256Mi"
      default:
        cpu: "500m"
        memory: "512Mi"
```

Applies restrictions to individual containers.

### Example 2: Pod

```yaml
spec:
  limits:
    - type: Pod
      min:
        cpu: "200m"
        memory: "256Mi"
      max:
        cpu: "4"
        memory: "4Gi"
```

Applies restrictions to the aggregate resource requests and limits of all containers in a Pod.

### Example 3: PersistentVolumeClaim

```yaml
spec:
  limits:
    - type: PersistentVolumeClaim
      min:
        storage: "1Gi"
      max:
        storage: "20Gi"
```

Applies restrictions to storage requests made through PersistentVolumeClaims.

**Important:** `default` and `defaultRequest` are used with Container LimitRanges. They are not applicable to Pod or PersistentVolumeClaim LimitRanges.

---

# Part 3: ResourceQuota vs LimitRange

## 8. What Is the Difference Between ResourceQuota and LimitRange?

| ResourceQuota | LimitRange |
|---|---|
| Controls total resource consumption in a namespace. | Controls resource constraints for individual containers, Pods, or PVCs. |
| Defines aggregate CPU and memory quotas. | Defines default, minimum, and maximum resource values. |
| Can restrict the number of Pods and PVCs. | Can restrict individual PVC storage requests. |
| Prevents a namespace from consuming excessive resources. | Prevents individual workloads from requesting unreasonable resources. |
| Works at the namespace level. | Works at the namespace level. |

### Easy Way to Remember

**ResourceQuota:** How much can the entire namespace consume?

**LimitRange:** How much can an individual container, Pod, or PVC request?

## 9. How Do ResourceQuota and LimitRange Work Together?

Example production scenario:

A company has a `development` namespace.

- ResourceQuota allows a maximum of 10 Pods.
- Total CPU requests cannot exceed 2 cores.
- Total memory requests cannot exceed 4Gi.
- LimitRange applies a default CPU request of 200m to containers.
- LimitRange applies a default memory request of 256Mi to containers.
- Each container must follow the configured minimum and maximum resource values.

When a developer creates a Pod:

1. The API Server receives the Pod creation request.
2. LimitRange admission applies missing defaults and validates resource boundaries.
3. ResourceQuota admission checks whether the namespace has sufficient quota.
4. If the request is valid and quota is available, the Pod is accepted.
5. If the request violates LimitRange or exceeds ResourceQuota, the request is rejected.

**Architecture:**

```text
             Kubernetes Cluster
                     |
             Development Namespace
                     |
              Pod Creation Request
                     |
                 API Server
                     |
              LimitRange Admission
              /                \
        Apply Defaults       Validate Min/Max
              \                /
               ResourceQuota
                     |
              Check Used/Hard
                     |
              +------+------+
              |             |
           Accepted       Rejected
              |
          Pod Created
```

