# Kubernetes and Kind Commands

## 1. Verify Installed Tools

```bash
docker version
# Displays Docker client and server versions and checks connectivity to the Docker Engine.

docker --version
# Displays the installed Docker CLI version.

kind version
# Displays the installed Kind version.

kubectl version --client
# Displays the installed kubectl client version.
```

## 2. Create and Manage Kind Clusters

```bash
kind get clusters
# Lists all existing Kind clusters.

kind create cluster
# Creates a Kind cluster using the default configuration.

kind create cluster --name dev
# Creates a Kind cluster named dev.

kind create cluster --name dev --config cluster.yaml
# Creates a cluster using the configuration defined in cluster.yaml.

kind get nodes
# Lists the nodes belonging to Kind clusters.

kind delete cluster --name dev
# Deletes the Kind cluster named dev.
```

**Note:** In `cluster.yaml`, Kind node roles such as `control-plane` and `worker` determine the cluster's node topology. Kind nodes run as Docker containers.

## 3. Cluster Information

```bash
kubectl cluster-info
# Displays the Kubernetes control-plane endpoint and cluster service information.

kubectl get nodes
# Lists cluster nodes and their status, roles, age, and Kubernetes version.

kubectl get nodes -o wide
# Displays additional node details, including IP addresses, operating system, and container runtime.

kubectl describe node <node-name>
# Displays detailed node information, conditions, resource capacity, allocated resources, and events.
```

## 4. Kubernetes Contexts and Kubeconfig

```bash
kubectl config get-contexts
# Lists configured contexts, clusters, users, and namespaces.

kubectl config current-context
# Displays the currently selected context.

kubectl config use-context <context-name>
# Switches to the specified Kubernetes context.

kubectl config view
# Displays the merged kubeconfig configuration.

kubectl config get-clusters
# Lists cluster names configured in kubeconfig.

kubectl config get-users
# Lists user names configured in kubeconfig.
```

**Note:** A context identifies a cluster, a user, and optionally a default namespace. The active context determines which cluster kubectl targets.

## 5. Node Scheduling Management

```bash
kubectl cordon <node-name>
# Marks a node as unschedulable for new Pods.

kubectl uncordon <node-name>
# Allows new Pods to be scheduled on the node again.

kubectl drain <node-name> --ignore-daemonsets
# Evicts eligible Pods and prepares a node for maintenance.
# Use only after understanding PodDisruptionBudgets and workload availability.
```

**Note:** `cordon` does not stop existing Pods. `drain` attempts to evict eligible Pods; DaemonSet-managed Pods are not evicted by this command.

## 6. List Pods

```bash
kubectl get pods
# Lists Pods in the current namespace.

kubectl get pods -A
# Lists Pods across all namespaces.

kubectl get pods -n kube-system
# Lists Kubernetes system Pods.

kubectl get pods -n kube-system -o wide
# Displays system Pods with additional details, including node placement and Pod IPs.

kubectl get pods -o wide
# Displays Pods with their IP addresses and assigned nodes.

kubectl get pods --show-labels
# Lists Pods along with their labels.
```

## 7. Inspect and Troubleshoot Pods

```bash
kubectl describe pod <pod-name>
# Displays Pod details, container states, conditions, and events.

kubectl describe pod <pod-name> -n <namespace>
# Inspects a Pod in the specified namespace.

kubectl logs <pod-name>
# Displays logs from a Pod's default container.

kubectl logs <pod-name> -n <namespace>
# Displays logs from a Pod in the specified namespace.

kubectl logs <pod-name> -c <container-name>
# Displays logs from a specific container in a Pod.

kubectl logs <pod-name> --previous
# Displays logs from the previous terminated container instance, if available.

kubectl get pod <pod-name> -o yaml
# Displays the Pod definition and current state in YAML format.

kubectl exec -it <pod-name> -- sh
# Opens an interactive shell inside a Pod, if the container has sh installed.
```

## 8. Create and Delete Resources

```bash
kubectl apply -f pod.yaml
# Creates or updates resources defined in pod.yaml.

kubectl create -f pod.yaml
# Creates resources defined in pod.yaml.

kubectl delete -f pod.yaml
# Deletes resources defined in pod.yaml.

kubectl delete pod <pod-name>
# Deletes a specific Pod.

kubectl delete pod <pod-name> -n <namespace>
# Deletes a Pod in the specified namespace.
```

**Note:** Prefer `kubectl apply` for declarative configuration management. A Pod managed by a Deployment may be recreated after deletion.

## 9. Namespaces and Common Resources

```bash
kubectl get namespaces
# Lists all namespaces.

kubectl get deployments -A
# Lists Deployments across all namespaces.

kubectl get services -A
# Lists Services across all namespaces.

kubectl get replicasets -A
# Lists ReplicaSets across all namespaces.

kubectl get all -A
# Lists common resource types across all namespaces.
# Note: This does not include every Kubernetes resource type.

kubectl get events -A
# Lists events across all namespaces.
```

## 10. Resource YAML and Configuration Inspection

```bash
kubectl get pod <pod-name> -o yaml
# Displays a Pod's full YAML representation.

kubectl get deployment <deployment-name> -o yaml
# Displays a Deployment's YAML representation.

kubectl explain pod
# Explains the Pod resource schema.

kubectl explain pod.spec
# Explains fields under the Pod spec.

kubectl explain deployment.spec
# Explains fields under a Deployment spec.
```

## 11. Useful Output and Filtering Options

```bash
kubectl get pods -o wide
# Displays additional Pod information.

kubectl get pods -w
# Watches for changes to Pod information.

kubectl get nodes -o yaml
# Displays node objects in YAML format.

kubectl get pods --sort-by=.metadata.creationTimestamp
# Sorts Pods by creation timestamp.

kubectl get pods -l app=nginx
# Lists Pods matching the label app=nginx.

kubectl get pods -n <namespace> --field-selector=status.phase=Running
# Lists Running Pods in the specified namespace.
```

## 12. Quick Troubleshooting Workflow

```bash
# 1. Check whether the cluster is reachable.
kubectl cluster-info

# 2. Check node health.
kubectl get nodes -o wide

# 3. Check Pod status.
kubectl get pods -A

# 4. Inspect a problematic Pod.
kubectl describe pod <pod-name> -n <namespace>

# 5. Check application logs.
kubectl logs <pod-name> -n <namespace>

# 6. Inspect recent cluster events.
kubectl get events -A

# 7. Check the relevant workload.
kubectl get deployments -A
```

## Important Reminders

- `kubectl` communicates with the Kubernetes API Server using the active kubeconfig context.
- `kind` creates and manages local Kubernetes clusters using Docker containers as nodes.
- A node marked `NotReady` may have health, connectivity, or resource problems.
- A Pod in `Pending` may be waiting for scheduling, storage, or other prerequisites.
- `kubectl describe` and `kubectl get events` are useful for troubleshooting.
- `kubectl logs` shows container output, while `kubectl describe` provides events and resource details.
- Use the correct namespace when inspecting or modifying resources.
