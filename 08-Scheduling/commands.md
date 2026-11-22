# Kubernetes Scheduling Commands

## 1. Node Labels

```bash
# Add a label to a node
kubectl label nodes worker-1 disktype=ssd

# Remove a label from a node
kubectl label nodes worker-1 disktype-

# Verify node labels
kubectl get nodes --show-labels

# Display details of a specific node, including labels
kubectl describe node worker-1

# Update an existing label using --overwrite
kubectl label nodes worker-1 disktype=hdd --overwrite
```

**Note:** When a Pod uses the following configuration, Kubernetes schedules it only on nodes having the matching label.

```yaml
spec:
  nodeSelector:
    disktype: ssd
```

## 2. Node Taints

```bash
# Apply a NoSchedule taint to a node
kubectl taint nodes worker-1 app=database:NoSchedule

# General taint command syntax
kubectl taint nodes <node-name> key=value:effect

# Apply a NoSchedule taint
kubectl taint nodes worker-1 app=database:NoSchedule

# Display detailed node information, including taints
kubectl describe node worker-1

# Remove a specific NoSchedule taint
kubectl taint nodes worker-1 app=database:NoSchedule-
```

## 3. Pod Tolerations

```bash
# Display detailed Pod information, including tolerations
kubectl describe pod nginx

# Display Pod scheduling details
kubectl get pod nginx -o wide

# Display Pod configuration, including tolerations
kubectl get pod nginx -o yaml
```

## 4. PriorityClass

```bash
# Create a PriorityClass
kubectl apply -f priorityclass.yaml

# List all PriorityClasses
kubectl get priorityclass

# Display detailed information about a PriorityClass
kubectl describe priorityclass high-priority

# Display all PriorityClasses in YAML format
kubectl get priorityclass -o yaml

# Delete a PriorityClass
kubectl delete priorityclass high-priority
```

## 5. Pod Scheduling Verification

```bash
# Check all nodes
kubectl get nodes

# Check Pod status
kubectl get pods

# Check Pod scheduling events and conditions
kubectl describe pod <pod-name>

# Watch Pod status continuously
kubectl get pods -w

# Check which node is running the Pod
kubectl get pod <pod-name> -o wide

# Check scheduling-related events
kubectl get events --sort-by=.metadata.creationTimestamp
```