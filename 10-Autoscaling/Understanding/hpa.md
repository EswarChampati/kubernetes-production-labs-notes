# Horizontal Pod Autoscaler (HPA)

## 1. Complete HPA YAML

**Example:** Automatically scale an Nginx Deployment between 2 and 10 replicas when average CPU utilization reaches 70%.

**File:** `hpa.yaml`

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nginx-hpa
  namespace: default

spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx

  minReplicas: 2
  maxReplicas: 10

  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70

  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:  # how many pods Kubernetes is allowed to add or remove within a particular time period.
      # Pods: Controls scaling based on a fixed number of pods.
      # Percent: Controls scaling based on a percentage of the current number of replicas.
        - type: Percent
          value: 100
          periodSeconds: 60

    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Percent
          value: 50
          periodSeconds: 60
```

### Prerequisites

- Deployment named `nginx` must exist.
- Its containers should define CPU resource requests for CPU utilization-based HPA.
- Metrics Server must be installed and working.

## 2. Explanation of Each Key and Its Options

### A. Basic Kubernetes Fields

| Key | Mandatory? | Purpose / Values |
|---|---|---|
| `apiVersion` | Yes | `autoscaling/v2` |
| `kind` | Yes | `HorizontalPodAutoscaler` |
| `metadata.name` | Yes | HPA resource name |
| `metadata.namespace` | No | Namespace; defaults to current namespace |
| `spec` | Yes | HPA configuration |

### B. `scaleTargetRef`

Identifies which workload HPA should scale.

```yaml
scaleTargetRef:
  apiVersion: apps/v1
  kind: Deployment
  name: nginx
```

| Key | Purpose | Possible values |
|---|---|---|
| `apiVersion` | Target workload API | `apps/v1` |
| `kind` | Workload type | Deployment, StatefulSet, or another supported scalable resource |
| `name` | Target workload name | `nginx`, `backend`, etc. |

### C. Replica Configuration

```yaml
minReplicas: 2
maxReplicas: 10
```

| Key | Purpose |
|---|---|
| `minReplicas` | Minimum number of replicas; defaults to 1 |
| `maxReplicas` | Maximum number of replicas; required |

HPA can scale from 2 to 10 replicas, but never below 2 or above 10.

### D. `metrics`

Defines which metrics HPA monitors.

| Metric type | Purpose | Example |
|---|---|---|
| Resource | CPU and memory utilization | CPU 70% |
| Pods | Metrics averaged across Pods | Requests per second per Pod |
| Object | Metric associated with another Kubernetes object | Requests per second for an Ingress |
| External | Metrics from outside Kubernetes | Queue length, cloud metrics |

**Resource metric example: CPU**

```yaml
metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

**Memory example:**

```yaml
metrics:
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### E. Target Types

| Target type | Meaning |
|---|---|
| `Utilization` | Target percentage of requested CPU/memory |
| `AverageValue` | Target average metric value per Pod |
| `Value` | Target absolute metric value (used with Object/External metrics) |

Example:

```yaml
target:
  type: AverageValue
  averageValue: 500m
```

This requests an average CPU usage target of 500 millicores per Pod.

### F. `behavior`

Controls how quickly HPA scales up or down.

```yaml
behavior:
  scaleUp:
    stabilizationWindowSeconds: 0
    policies:
      - type: Percent
        value: 100
        periodSeconds: 60

  scaleDown:
    stabilizationWindowSeconds: 300
    policies:
      - type: Percent
        value: 50
        periodSeconds: 60
```

| Key | Purpose |
|---|---|
| `scaleUp` | Controls scale-up behaviour |
| `scaleDown` | Controls scale-down behaviour |
| `stabilizationWindowSeconds` | Waits before applying a scaling recommendation |
| `policies` | Defines scaling limits |
| `type: Percent` | Limits scaling by percentage |
| `type: Pods` | Limits scaling by number of Pods |
| `value` | Maximum allowed change |
| `periodSeconds` | Time window for applying the policy |
| `selectPolicy` | Chooses which policy to apply: `Max`, `Min`, or `Disabled` |

Example: `value: 100` with `type: Percent` means HPA can increase replicas by up to 100% within the specified period.

## 3. HPA Metric Types

### 1. Resource Metrics – CPU and Memory

Monitors CPU and memory utilization across containers in each Pod.

```yaml
metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70

  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

| Metric | What it monitors |
|---|---|
| `cpu` | CPU utilization |
| `memory` | Memory utilization |

**Container-specific CPU and memory:** You can use `ContainerResource` to scale based on a particular container rather than the aggregate Pod resource metric.

```yaml
metrics:
  - type: ContainerResource
    containerResource:
      name: cpu
      container: nginx
      target:
        type: Utilization
        averageUtilization: 70
```

### 2. Pods Metrics – Application-Level Metrics

Monitors a metric averaged across Pods.

**Example:** HTTP requests per second per Pod.

```yaml
metrics:
  - type: Pods
    pods:
      metric:
        name: http_requests_per_second
      target:
        type: AverageValue
        averageValue: "100"
```

Requires a Custom Metrics API provider, such as Prometheus Adapter.

### 3. Object Metrics – Kubernetes Object Metrics

Monitors a metric associated with a particular Kubernetes object, such as an Ingress.

```yaml
metrics:
  - type: Object
    object:
      describedObject:
        apiVersion: networking.k8s.io/v1
        kind: Ingress
        name: ecommerce-ingress
      metric:
        name: requests_per_second
      target:
        type: Value
        value: "1000"
```

Example: Scale the backend based on requests associated with an Ingress.

Requires a Custom Metrics API provider.

### 4. External Metrics – Kafka, RabbitMQ and Cloud Metrics

Monitors metrics coming from outside the Kubernetes resource metrics API.

**Example:** Kafka consumer lag.

```yaml
metrics:
  - type: External
    external:
      metric:
        name: kafka_consumer_lag
        selector:
          matchLabels:
            topic: orders
      target:
        type: AverageValue
        averageValue: "100"
```

This example targets an average lag of 100 messages per Pod.

Requires an External Metrics API provider, such as Prometheus Adapter or KEDA.

### 5. Complete Comparison

| Metric type | Examples | API provider |
|---|---|---|
| Resource | CPU, Memory | Metrics Server |
| ContainerResource | Specific container CPU/Memory | Metrics Server |
| Pods | HTTP requests per Pod | Custom Metrics API |
| Object | Ingress requests | Custom Metrics API |
| External | Kafka lag, RabbitMQ queue length | External Metrics API |
