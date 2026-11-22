# Kubernetes Pods — Interview Questions and Answers

## 1. What Is the Difference Between `kubectl apply` and `kubectl edit`?

**`kubectl apply -f filename.yaml`**
- Creates or updates resources using a YAML manifest.
- Preferred for declarative configuration management.

**`kubectl edit pod <pod-name>`**
- Opens an existing resource for direct editing.
- Changes are sent to the Kubernetes API Server.
- Some Pod fields are immutable and cannot be changed directly.

## 2. What Is the Use of Labels in Kubernetes?

Labels are key-value pairs used to identify and organize Kubernetes resources. They are commonly used by selectors in Services and other Kubernetes resources.

Examples:

```bash
# Get Pods with the app=nginx label
kubectl get pods -l app=nginx

# Get Pods with the environment=lab label
kubectl get pods -l environment=lab

# Display labels alongside Pod information
kubectl get pods --show-labels
```

## 3. How Does `kubectl apply -f pod.yaml` Work Internally?

1. `kubectl` reads the manifest and sends the requested configuration to the Kubernetes API Server.
2. The API Server authenticates, authorizes, and validates the request.
3. The resource is persisted in etcd.
4. The scheduler watches for unscheduled Pods and assigns a suitable node.
5. The kubelet on the selected node works with the container runtime to pull the image, create the container, and start it.
6. The kubelet reports the observed Pod status through the API Server.

Kubernetes continuously monitors the resource state. A Pod being Running does not necessarily mean that the application is Ready to serve traffic.

## 4. What Are the Different Port Options in Kubernetes YAML?

| Field | Purpose |
|---|---|
| `containerPort` | Declares a port associated with a container. It does not expose the application externally by itself. |
| `port` | The port exposed by a Kubernetes Service. |
| `targetPort` | The destination port on the Pod to which the Service forwards traffic. |
| `nodePort` | A port exposed on cluster nodes for a NodePort Service or a LoadBalancer Service using NodePort allocation. |
| `hostPort` | Maps a port on the node to a port on the Pod. |

Note: `port`, `targetPort`, and `nodePort` belong to a Service manifest, whereas `containerPort` and `hostPort` are declared in a container's Pod specification.

## 5. Explain the Restart Policy in a Pod Manifest

`restartPolicy` is a string field under Pod-level `spec`. It determines whether Kubernetes restarts a container after it terminates.

### Always

- Restarts the container whenever it terminates, whether it exits successfully or unsuccessfully.
- Used for long-running applications, such as web servers and APIs.
- The default Pod restart policy.

### OnFailure

- Restarts the container when it terminates with a non-zero exit code.
- Does not restart it after a successful exit.
- Supported for Job Pod templates.

### Never

- Does not restart the container after it terminates, regardless of the exit code.
- Useful for tasks where automatic container restarts are not wanted.
- Supported for Job Pod templates.

Example:

```yaml
spec:
  restartPolicy: Always
```

Important: A restart policy controls container restarts within a Pod. It does not itself recreate a deleted Pod.

## 6. What Is Port Forwarding in Kubernetes?

Port forwarding allows you to access an application running inside a Pod from your local machine without creating an externally exposed Service.

Example:

```bash
kubectl port-forward pod/nginx-pod 8080:80
```

- `8080`: Local machine port.
- `80`: Destination port on the Pod.

You can then access the forwarded application at `http://localhost:8080`, assuming the application is listening on the destination port.

## 7. What Is `kubectl exec`?

`kubectl exec` executes a command inside a running container in a Pod. It is useful for debugging, inspecting files, testing connectivity, and troubleshooting applications.

Syntax:

```bash
kubectl exec -it <pod-name> -- <command>
```

Example:

```bash
kubectl exec -it basic-pod -- /bin/sh
```

This opens an interactive shell in the Pod's default container if `/bin/sh` is available.

For a specific container:

```bash
kubectl exec -it <pod-name> -c <container-name> -- /bin/sh
```

## 8. What Are Init Containers?

Init containers are specialized containers that run before the main application containers in a Pod. Application containers start only after all init containers have completed successfully.

Common use cases:

- Waiting for a dependency, such as a database, to become available.
- Creating required files or directories.
- Downloading configuration or other setup data.

If an init container fails, Kubernetes retries it according to the Pod's restart policy, subject to the workload's configuration.

## 9. What Are `command` and `args` in Pod or Deployment YAML?

These fields determine what a container executes when it starts.

- `command`: Overrides the image's default ENTRYPOINT.
- `args`: Overrides the image's default CMD arguments.

Example:

```yaml
containers:
  - name: example
    image: busybox:1.36
    command: ["sh", "-c"]
    args: ["echo Hello Kubernetes; sleep 3600"]
```

Here, `command` specifies the executable and its initial arguments, while `args` provides the command string passed to the shell.

## 10. CrashLoopBackOff vs. ErrImagePull vs. ImagePullBackOff

**CrashLoopBackOff**
- The container starts and repeatedly terminates.
- Kubernetes delays subsequent restart attempts using exponential backoff.

**ErrImagePull**
- Kubernetes attempts to pull the container image but fails.

**ImagePullBackOff**
- Image pulling has failed, and Kubernetes waits before retrying.

Interview tip: `ErrImagePull` indicates an image-pull failure, `ImagePullBackOff` indicates a delayed retry, and `CrashLoopBackOff` indicates repeated container termination with restart backoff.

## 11. What Causes CrashLoopBackOff?

CrashLoopBackOff occurs when a container repeatedly starts and terminates, causing Kubernetes to delay the next restart attempt.

Common causes:

- Application crashes.
- Incorrect commands or arguments.
- Missing configuration or dependencies.
- Failed application startup.
- Out-of-memory termination.

Useful troubleshooting commands:

```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl logs <pod-name> --previous
```

The previous logs are particularly useful when the container has already restarted.

## 12. What Are the Different Container States?

Kubernetes reports three primary container states:

- **Waiting:** The container is waiting for something before it can run, such as an image pull or configuration setup.
- **Running:** The container's process is running.
- **Terminated:** The container's process has finished or exited, with an exit code and termination details.

Note: `CrashLoopBackOff` is commonly shown as a waiting reason, not a separate container state.

## 13. What Is CrashLoopBackOff?

CrashLoopBackOff indicates that a container repeatedly terminates and Kubernetes is delaying the next restart attempt using a backoff mechanism.

It is a displayed waiting reason, not a Pod phase.

## 14. Does `containerPort` Expose a Pod to External Clients?

No. Declaring `containerPort` in a Pod manifest does not, by itself, expose the application externally.

For example:

```yaml
ports:
  - containerPort: 80
```

This documents the port associated with the container. It does not create a Service, open a firewall port, or configure external routing.

To provide access, you may use a Service, Ingress, Gateway, or another appropriate networking mechanism.
