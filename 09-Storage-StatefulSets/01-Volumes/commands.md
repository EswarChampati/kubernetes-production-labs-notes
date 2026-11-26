# Kubernetes Volumes – Commands

## 1. Inspect Pod Volumes

```bash
# Check volumes attached to a Pod
kubectl describe pod <pod-name>
```

Look for the following sections:
- Volumes
- Mounts
- Node

```bash
# Check volume details in YAML format
kubectl get pod <pod-name> -o yaml

# Display detailed Pod information
kubectl describe pod <pod-name>
```

## 2. Access Files Inside Containers

```bash
# Open a shell inside the container
kubectl exec -it <pod-name> -- sh

# List files and directories
kubectl exec -it <pod-name> -- ls -l

# Check a specific mount directory
kubectl exec -it <pod-name> -- ls -l /data

# Check disk usage inside the container
kubectl exec -it <pod-name> -- df -h
```

### Access Files in a Shared emptyDir Volume

```bash
# Read the shared file from the Pod
kubectl exec emptydir-shared -- cat /shared/messages.log

# Enter the writer container
kubectl exec -it emptydir-shared -c writer -- sh

# Execute a command inside the reader container
kubectl exec emptydir-shared -c reader -- cat /shared/messages.log
```

**Important:** When you don't specify `-c` (container name), Kubernetes selects the default container if configured through the `kubectl.kubernetes.io/default-container` annotation. Otherwise, it typically selects the first container in the Pod.

For multi-container Pods, use `-c` to explicitly select the container.

## 3. Inspect Node Storage

```bash
# Check node details
kubectl describe node <node-name>

# Check node information
kubectl get nodes -o wide

# Check filesystem usage on the worker node
df -h
```

## 4. Verify Volume Mounts

```bash
# Display Pod configuration
kubectl get pod <pod-name> -o yaml

# Display detailed Pod information
kubectl describe pod <pod-name>

# Check files inside the mounted directory
kubectl exec -it <pod-name> -- ls -la <mount-path>
```

## 5. Docker Commands (Inside Kubernetes Worker Nodes)

These commands are useful when working with Kind clusters because Kind runs Kubernetes nodes as Docker containers when using the Docker provider.

```bash
# List all Docker containers
docker ps

# Enter a worker node using Bash
docker exec -it k8s-lab-worker2 bash

# Enter a worker node using Shell (if Bash is unavailable)
docker exec -it k8s-lab-worker2 sh

# Execute a command directly inside the worker node
docker exec k8s-lab-worker2 ls -l /var/local

# Check a file on the worker node
docker exec k8s-lab-worker2 cat /var/local/hostpath-lab/demo.txt
```

**Important:** These Docker commands execute inside the Kind node container, not inside an application Pod.

## 6. Kubernetes Commands (Inside Pods)

```bash
# Enter a Pod's container
kubectl exec -it <pod-name> -- sh

# Execute a command directly inside a Pod
kubectl exec <pod-name> -- ls -l /

# Read a file inside the container
kubectl exec <pod-name> -- cat /node-data/demo.txt

# Enter a specific container in a multi-container Pod
kubectl exec -it <pod-name> -c <container-name> -- sh

# Enter the writer container
kubectl exec -it emptydir-shared -c writer -- sh

# Execute a command inside the reader container
kubectl exec emptydir-shared -c reader -- cat /shared/messages.log
```

## 7. Understanding Where Commands Execute

| Command | Execution Location | Purpose |
|---|---|---|
| `kubectl describe pod` | Local machine via API Server | Inspect Pod volumes and mounts. |
| `kubectl exec` | Inside application container | Access mounted files and directories. |
| `kubectl describe node` | Local machine via API Server | Inspect node information. |
| `docker ps` | Local machine | List Docker containers, including Kind nodes. |
| `docker exec` | Inside Kind node container | Inspect worker node filesystem. |
| `df -h` | Wherever the command is executed | Check filesystem usage. |

**Important distinction:**

- `kubectl exec` → Executes commands inside an application container.
- `docker exec` → Executes commands inside a Docker container, such as a Kind worker node.
- `kubectl describe` → Retrieves Kubernetes resource information through the API Server.

For `hostPath`, you can use `docker exec` to inspect the actual directory inside the Kind worker node and `kubectl exec` to inspect the same mounted directory from the application container.