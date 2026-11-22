# Kubernetes Pod Commands

## 1. Create and List Pods

```bash
kubectl apply -f filename.yaml
# Creates or updates resources defined in the YAML file.

kubectl get pods
# Lists Pods in the current namespace.

kubectl get pods -A
# Lists Pods across all namespaces.

kubectl get pods -w
# Watches Pod changes continuously.

kubectl get pods -n <namespace> -o wide
# Lists Pods in the specified namespace with additional details.

kubectl get pods -o wide
# Displays Pod IP addresses and node placement.

kubectl get pod <pod-name> --show-labels
# Displays the labels assigned to a specific Pod.
```

## 2. View Pod Logs

```bash
kubectl logs <pod-name>
# Displays logs from the Pod's default container.

kubectl logs -f <pod-name>
# Streams new log output continuously.

kubectl logs -f <pod-name> -c <container-name>
# Streams logs from a specific container in the Pod.

kubectl logs <pod-name> --previous
# Displays logs from the previous terminated container instance, if available.

kubectl logs <pod-name> --timestamps
# Includes timestamps in log output.

kubectl logs <pod-name> --tail=50
# Displays the last 50 log lines.

kubectl logs <pod-name> --since=10m
# Displays logs from approximately the last 10 minutes.

kubectl logs <pod-name> -c <container-name>
# Displays logs from a specific container.
```

## 3. Inspect Pods

```bash
kubectl describe pod <pod-name>
# Displays Pod details, container states, conditions, and events.

kubectl describe pod <pod-name> -n <namespace>
# Inspects a Pod in the specified namespace.

kubectl get pod <pod-name> -o yaml
# Displays the Pod definition and current state in YAML format.
```

## 4. Delete Pods and Resources

```bash
kubectl delete pod <pod-name>
# Deletes a Pod in the current namespace.

kubectl delete pod <pod-name> -n <namespace>
# Deletes a Pod in the specified namespace.

kubectl delete -f filename.yaml
# Deletes resources defined in the specified YAML file.

kubectl delete -f .
# Deletes resources defined in supported manifest files in the current directory.
```

**Important:** If a Pod is managed by a Deployment or another controller, Kubernetes may create a replacement Pod after deletion. A standalone Pod created directly from a Pod manifest is not automatically recreated after deletion.

## 5. Port Forwarding

```bash
kubectl port-forward pod/<pod-name> 8080:80
# Forwards local port 8080 to port 80 on the specified Pod.
```

The format is:

`LOCAL_PORT:POD_PORT`

- `8080`: Port on your local machine.
- `80`: Destination port on the Pod's network endpoint.

By default, port forwarding listens on localhost. It is useful for accessing an application locally without exposing it through an external Service.

## 6. Execute Commands Inside a Container

```bash
kubectl exec -it <pod-name> -- <command>
# Executes a command inside the Pod's default container.

kubectl exec -it <pod-name> -- /bin/sh
# Opens an interactive shell if /bin/sh is available.

kubectl exec -it <pod-name> -c <container-name> -- /bin/sh
# Opens a shell in a specific container.
```

**Note:** Minimal container images may not include a shell or debugging utilities.
