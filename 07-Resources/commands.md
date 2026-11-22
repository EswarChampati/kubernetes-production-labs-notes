# Kubernetes Resource Management — Commands

## 1. Pod Resource Inspection

```bash
# Check Pod status, restart count and age
kubectl get pods

# Display additional Pod information
kubectl get pods -o wide

# Check detailed Pod and container resource information
kubectl describe pod <pod-name>

# Check Pod resource configuration in YAML
kubectl get pod <pod-name> -o yaml

# Check previous container logs after a restart
kubectl logs <pod-name> --previous

# Check current container logs
kubectl logs <pod-name>

# Check logs from a specific container
kubectl logs <pod-name> -c <container-name>
```

Using `kubectl describe pod`, we can check:

- CPU and memory requests.
- CPU and memory limits.
- QoS class.
- Container restart count.
- Last termination reason.
- OOMKilled status.
- Resource-related events.

## 2. ResourceQuota Commands

### List ResourceQuotas

```bash
# List all ResourceQuotas in the current namespace
kubectl get resourcequota

# Short form
kubectl get quota

# List ResourceQuotas in all namespaces
kubectl get resourcequota -A

# List ResourceQuotas in a specific namespace
kubectl get resourcequota -n <namespace>
```

### Inspect ResourceQuota

```bash
# Describe ResourceQuota and check used and hard limits
kubectl describe resourcequota <quota-name> -n <namespace>

# Get ResourceQuota in YAML format
kubectl get resourcequota <quota-name> -n <namespace> -o yaml
```

### Create and Delete ResourceQuota

```bash
# Create ResourceQuota using YAML
kubectl apply -f resourcequota.yaml

# Delete ResourceQuota
kubectl delete resourcequota <quota-name> -n <namespace>

# Delete ResourceQuota using YAML
kubectl delete -f resourcequota.yaml
```

## 3. LimitRange Commands

### List LimitRanges

```bash
# List all LimitRanges in the current namespace
kubectl get limitrange

# Short form
kubectl get limits

# List LimitRanges in all namespaces
kubectl get limitrange -A

# List LimitRanges in a specific namespace
kubectl get limitrange -n <namespace>
```

### Inspect LimitRange

```bash
# Describe LimitRange and check default, minimum and maximum values
kubectl describe limitrange <limitrange-name> -n <namespace>

# Get LimitRange configuration in YAML
kubectl get limitrange <limitrange-name> -n <namespace> -o yaml
```

### Create and Delete LimitRange

```bash
# Create LimitRange using YAML
kubectl apply -f limitrange.yaml

# Delete LimitRange
kubectl delete limitrange <limitrange-name> -n <namespace>

# Delete LimitRange using YAML
kubectl delete -f limitrange.yaml
```

## 4. Check Node Resource Capacity

```bash
# Check node CPU and memory capacity
kubectl describe node <node-name>

# Check resource usage across nodes
kubectl top nodes

# Check resource usage across Pods
kubectl top pods

# Check resource usage of a specific Pod
kubectl top pod <pod-name>

# Check container-level resource usage
kubectl top pod <pod-name> --containers
```

Note: `kubectl top` requires the Metrics Server to be installed and operational.

## 5. Troubleshooting Commands

```bash
# Check Pod status and restart count
kubectl get pods

# Inspect resource requests, limits and QoS
kubectl describe pod <pod-name>

# Check previous container logs
kubectl logs <pod-name> --previous

# Check ResourceQuota usage
kubectl describe resourcequota <quota-name> -n <namespace>

# Check LimitRange restrictions
kubectl describe limitrange <limitrange-name> -n <namespace>

# Check node resource capacity and allocation
kubectl describe node <node-name>

# Check current node resource consumption
kubectl top nodes

# Check current Pod resource consumption
kubectl top pods
```

## Important Reminders

- Requests determine the resources used by the scheduler for placement.
- CPU limits are enforced through throttling.
- Memory limits can result in OOMKilled containers.
- ResourceQuota controls aggregate resource consumption within a namespace.
- LimitRange defines default, minimum and maximum resource values.
- QoS classes are Guaranteed, Burstable and BestEffort.
- `kubectl describe pod` is one of the most useful troubleshooting commands.
