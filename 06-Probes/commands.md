# Kubernetes Probes — Commands

There are no dedicated `kubectl` commands for executing probes manually. We mainly use Pod inspection, logs, and events to troubleshoot probe failures.

## 1. Describe Pod

```bash
kubectl describe pod <pod-name>
# Displays detailed information about the Pod.
```

Very important for probe troubleshooting.

You can check:

- Liveness probe configuration.
- Readiness probe configuration.
- Startup probe configuration.
- Probe failure events.
- Container restart count.
- Last termination reason.
- Container states and conditions.

## 2. Check Pod Status and Restart Count

```bash
kubectl get pods
# Lists Pods in the current namespace.

kubectl get pods -o wide
# Displays additional Pod information.

kubectl get pods -w
# Continuously watches Pod status changes.

kubectl get pod <pod-name>
# Displays the status and restart count of a specific Pod.

kubectl get pods -n <namespace>
# Lists Pods in a specific namespace.
```

## 3. Check Container Logs

```bash
kubectl logs <pod-name>
# Displays Pod container logs (default container).

kubectl logs <pod-name> -c <container-name>
# Displays logs from a specific container inside the Pod.

kubectl logs <pod-name> -c <container-name> --previous
# Displays logs from the previous terminated container instance.

kubectl logs <pod-name> --timestamps
# Includes timestamps in the log output.

kubectl logs <pod-name> -f
# Continuously streams container logs.
```

## 4. Check Pod Events

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
# Lists events in chronological order.

kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
# Lists events in a specific namespace.
```

Look for events such as:

- Liveness probe failed.
- Readiness probe failed.
- Startup probe failed.
- Container restarted.
- Back-off restarting failed container.

## 5. Troubleshooting Workflow

```bash
# Step 1: Check Pod status and restart count.
kubectl get pods

# Step 2: Inspect probe configuration and failure events.
kubectl describe pod <pod-name>

# Step 3: Check current container logs. We can see the requests made by the containers by the probe to the configured route 
kubectl logs <pod-name> -c <container-name>

# Step 4: Check previous crashed container logs.
kubectl logs <pod-name> -c <container-name> --previous

# Step 5: Check recent Kubernetes events.
kubectl get events --sort-by=.metadata.creationTimestamp
```

**Interview tip:** `kubectl describe pod` is one of the most important commands for identifying probe failures because it displays probe-related events, container states, and restart information.