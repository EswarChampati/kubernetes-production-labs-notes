# Kubernetes Resource Management — Interview Questions and Answers

## 1. What Are Requests and Limits in Kubernetes, and Why Are They Important?

In Kubernetes, Requests and Limits define how much CPU and memory a container needs and how much it is allowed to consume.

**Requests:**
- Define the amount of CPU and memory required by a container.
- Kubernetes Scheduler uses requests to decide which worker node is suitable for scheduling the Pod.
- Requests are used for scheduling decisions, not as a strict maximum usage limit.

**Limits:**
- Define the maximum CPU and memory a container is allowed to consume.
- CPU limits are enforced through CPU throttling.
- Memory limits can cause the container to be terminated with OOMKilled if it exceeds its memory limit.

### Why Do We Need Them?

- To prevent containers from consuming excessive resources.
- To ensure fair resource allocation between Pods.
- To avoid resource starvation on worker nodes.
- To improve cluster stability and performance.

**Easy way to remember:**

- Request = What the container needs.
- Limit = What the container is allowed to use.

**Important:** Requests and limits are configured at the container level, not directly at the Pod level. Pod-level resource requirements are calculated from its containers.

## 2. What Are the Units Used for CPU and Memory in Kubernetes?

CPU is measured in cores or millicores, whereas memory is measured in bytes, commonly represented using Ki, Mi and Gi.

### CPU Units

| Value | Meaning |
|---|---|
| `1` | 1 CPU core |
| `500m` | 0.5 CPU core |
| `250m` | 0.25 CPU core |
| `100m` | 0.1 CPU core |
| `2000m` | 2 CPU cores |

### Memory Units

| Value | Meaning |
|---|---|
| `128Mi` | 128 Mebibytes |
| `256Mi` | 256 Mebibytes |
| `512Mi` | 512 Mebibytes |
| `1Gi` | 1 Gibibyte |
| `2Gi` | 2 Gibibytes |

**Important:** Kubernetes also supports decimal SI units such as `M` and `G`. Binary units such as `Mi` and `Gi` are commonly used for memory configuration.

## 3. What Happens When We Create a Pod in Kubernetes, Especially With CPU and Memory Requests and Limits?

When we execute:

```bash
kubectl apply -f pod.yaml
```

The following steps happen:

1. **API Server:** Receives the Pod YAML and validates the resource requests and limits.
2. **etcd:** Stores the Pod configuration.
3. **Scheduler:** Checks CPU and memory requests and finds a suitable worker node with sufficient available allocatable resources.
4. **Kubelet:** Receives the Pod specification on the selected worker node.
5. **Container Runtime:** Pulls the image and creates the container.
6. **Resource Enforcement:**
   - Requests influence scheduling and resource allocation decisions.
   - CPU limits restrict maximum CPU usage through throttling.
   - Memory limits restrict memory usage; exceeding the limit can cause the container to be OOMKilled.
7. **Pod Running:** Once the containers start successfully, the Pod can enter the Running phase.

**Interview answer:** Requests help Kubernetes Scheduler identify a suitable node, whereas limits control the maximum CPU and memory consumption of containers.

## 4. What Happens If We Don't Specify Requests and Limits With Respect to ResourceQuota and LimitRange?

First, understand two important Kubernetes objects:

**ResourceQuota:** Controls the total CPU and memory resources that can be consumed by resources in a namespace.

**LimitRange:** Defines default, minimum and maximum CPU and memory requests and limits for containers in a namespace.

There are three common scenarios:

### Scenario 1: If We Specify Only Requests

Example:

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "256Mi"
```

- ResourceQuota checks the requested resources against the namespace quota.
- If LimitRange defines default limits, Kubernetes can automatically apply them.
- Otherwise, no container-level limit is applied unless another configuration provides one.

### Scenario 2: If We Specify Only Limits

Example:

```yaml
resources:
  limits:
    cpu: "1"
    memory: "512Mi"
```

- If requests are not specified, Kubernetes normally copies the limit values into the corresponding requests.
- ResourceQuota checks the resulting resource requests and limits against the namespace quota.
- LimitRange validates the configured values.

### Scenario 3: If We Specify Both Requests and Limits

Example:

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "256Mi"
  limits:
    cpu: "1"
    memory: "512Mi"
```

- ResourceQuota checks both requests and limits against the namespace quota.
- LimitRange validates minimum and maximum values.
- If the quota is exceeded or LimitRange rules are violated, Pod creation is rejected.

**Important:** When a LimitRange specifies defaults, Kubernetes can apply those defaults during admission. ResourceQuota and LimitRange work together to control resource consumption.

## 5. What Is OOMKilled in Kubernetes?

OOMKilled stands for Out Of Memory Killed.

It occurs when a container exceeds its memory limit and is terminated by the Linux out-of-memory mechanism.

### How Does It Work?

1. A container starts consuming memory.
2. Its memory consumption exceeds the configured memory limit.
3. The container is terminated.
4. Kubernetes reports the termination reason as `OOMKilled`.
5. The container is restarted based on the Pod's restart policy.

Example:

```yaml
resources:
  requests:
    memory: "128Mi"
  limits:
    memory: "256Mi"
```

If the container exceeds its 256Mi memory limit, it can be OOMKilled.

Check using:

```bash
kubectl describe pod <pod-name>
```

Look for:

```text
Last State: Terminated
Reason: OOMKilled
```

## 6. What Is CPU Throttling in Kubernetes?

CPU throttling occurs when a container tries to consume more CPU than its configured CPU limit.

Kubernetes enforces CPU limits using Linux CPU scheduling controls.

Example:

```yaml
resources:
  requests:
    cpu: "500m"
  limits:
    cpu: "1"
```

Here:
- The container requests 0.5 CPU core.
- The container can consume up to 1 CPU core.
- If it tries to consume more than the configured limit, CPU usage is throttled.

**Important difference:**

- Memory limit exceeded → Container can be OOMKilled.
- CPU limit exceeded → Container is throttled, not automatically terminated.

## 7. What Are QoS Classes in Kubernetes?

QoS stands for Quality of Service.

Kubernetes assigns a QoS class to each Pod based on its CPU and memory Requests and Limits.

There are three QoS classes:

### 1. Guaranteed

Conditions:

- CPU and Memory requests and limits must be specified for every container.
- Requests must be equal to limits for each resource in every container.

Example:

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "256Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

Characteristics:
- Gets the highest protection during memory-pressure eviction among the three QoS classes.
- Suitable for workloads that require predictable resource allocation.

### 2. Burstable

Conditions:

- At least one container has a CPU or Memory request or limit specified.
- The Pod does not meet the Guaranteed criteria.

Example:

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "128Mi"
  limits:
    cpu: "1"
    memory: "512Mi"
```

Characteristics:
- Can consume additional resources when available, subject to configured limits.
- Generally has lower eviction protection than Guaranteed Pods.

### 3. BestEffort

Conditions:

- No CPU or Memory requests or limits are specified for any container in the Pod.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: besteffort-pod
spec:
  containers:
    - name: nginx
      image: nginx:1.28
```

Characteristics:
- Has the lowest eviction protection during memory pressure.
- Does not have guaranteed CPU or memory resources.

### QoS Comparison

| QoS Class | Requests and Limits | Eviction Protection |
|---|---|---|
| Guaranteed | CPU and Memory requests = limits for every container. | Highest |
| Burstable | Some resources specified, but Guaranteed criteria not met. | Medium |
| BestEffort | No CPU or Memory requests or limits. | Lowest |

## 8. Which QoS Class Will Kubernetes Evict First When a Node Faces Memory Pressure?

Generally, BestEffort Pods are evicted first, followed by Burstable Pods, while Guaranteed Pods receive the highest protection.

The actual eviction order also depends on:
- Pod Priority.
- Whether memory usage exceeds the Pod's requests.
- How much the Pod exceeds its requests.

**Interview answer:** Kubernetes generally evicts BestEffort Pods first because they have no guaranteed resource requests, followed by Burstable Pods. Guaranteed Pods receive the highest protection against memory-pressure eviction.

## 9. What Is ResourceQuota in Kubernetes?

ResourceQuota is a Kubernetes object used to restrict the total amount of resources that can be consumed within a namespace.

It helps prevent one team or application from consuming all the available cluster resources.

### What Can ResourceQuota Control?

- Total CPU requests.
- Total CPU limits.
- Total Memory requests.
- Total Memory limits.
- Number of Pods.
- Number of Services.
- Number of ConfigMaps.
- Number of Secrets.
- Number of PersistentVolumeClaims.

Example:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: dev
spec:
  hard:
    requests.cpu: "4"
    requests.memory: "4Gi"
    limits.cpu: "8"
    limits.memory: "8Gi"
    pods: "10"
```

Here:
- Total CPU requests cannot exceed 4 cores.
- Total memory requests cannot exceed 4Gi.
- Total CPU limits cannot exceed 8 cores.
- Total memory limits cannot exceed 8Gi.
- The namespace can have a maximum of 10 Pods.

## 10. What Is LimitRange in Kubernetes?

LimitRange is a Kubernetes object used to define default, minimum and maximum resource values for containers or Pods within a namespace.

It helps enforce resource constraints when developers create workloads.

### What Can LimitRange Control?

- Default CPU requests.
- Default CPU limits.
- Default Memory requests.
- Default Memory limits.
- Minimum CPU and Memory.
- Maximum CPU and Memory.

Example:

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: dev-limits
  namespace: dev
spec:
  limits:
    - type: Container
      default:
        cpu: "500m"
        memory: "512Mi"
      defaultRequest:
        cpu: "250m"
        memory: "256Mi"
      min:
        cpu: "100m"
        memory: "128Mi"
      max:
        cpu: "2"
        memory: "2Gi"
```

Explanation:

| Field | Meaning |
|---|---|
| `type` | Specifies the resource scope, such as Container or Pod. |
| `default` | Default resource limits applied when omitted. |
| `defaultRequest` | Default resource requests applied when omitted. |
| `min` | Minimum allowed resource values. |
| `max` | Maximum allowed resource values. |

## 11. What Is the Difference Between ResourceQuota and LimitRange?

| ResourceQuota | LimitRange |
|---|---|
| Controls total resource consumption in a namespace. | Controls resource constraints for individual containers or Pods. |
| Defines aggregate CPU and Memory limits. | Defines default, minimum and maximum CPU and Memory values. |
| Can restrict the number of Pods, Services and other objects. | Can enforce resource defaults and boundaries. |
| Prevents a namespace from consuming excessive resources. | Prevents individual workloads from requesting unreasonable resources. |
| Works at the namespace level. | Works at the namespace level. |

**Easy way to remember:**

- ResourceQuota = How much can the entire namespace consume?
- LimitRange = How much can an individual container or Pod request or consume?

## 12. What Happens If a Pod Exceeds the ResourceQuota?

When a Pod creation or update request would exceed the namespace ResourceQuota, Kubernetes rejects the request.

For example:

If a namespace has a CPU request quota of 4 cores and the existing workloads already consume 3.5 cores of that quota, a new Pod requesting 1 CPU core will be rejected.

You may see an error similar to:

```text
exceeded quota: dev-quota,
requested: requests.cpu=1,
used: requests.cpu=3500m,
limited: requests.cpu=4
```

The Pod will not be created successfully until sufficient quota becomes available or the quota is increased.

## 13. What Happens If a Container Exceeds the LimitRange Maximum?

If a container requests or specifies a resource value beyond the configured LimitRange maximum, Kubernetes rejects the Pod creation or update request.

Example:

If LimitRange specifies:

```yaml
max:
  cpu: "2"
```

And the container specifies:

```yaml
limits:
  cpu: "3"
```

Kubernetes rejects the Pod because the configured CPU limit exceeds the allowed maximum.

## 14. Can We Use ResourceQuota and LimitRange Together?

Yes. Both are commonly used together in production environments.

Example:

```text
              Kubernetes Cluster
                      |
                Dev Namespace
                      |
              +-------+-------+
              |               |
         ResourceQuota    LimitRange
              |               |
       Total namespace    Individual
       resource limits    resource limits
              |               |
              +-------+-------+
                      |
                  Deployments
                      |
                    Pods
```

- ResourceQuota controls the overall resource consumption of the namespace.
- LimitRange defines resource defaults and boundaries for individual workloads.

**Production example:** A company can assign a total CPU quota of 20 cores to the development namespace and use LimitRange to prevent any individual container from requesting more than 2 cores.

