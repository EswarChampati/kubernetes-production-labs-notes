# Kubernetes Probes — Interview Questions and Answers

## 1. What Are Probes, and What Problems Do They Solve?

Kubernetes Probes are health-check mechanisms that Kubernetes uses to understand whether an application running inside a container is healthy, ready to receive traffic, or needs to be restarted.

They help Kubernetes identify application-level failures that may not be detected simply by checking whether a container is running.

There are three types of probes:

1. **Liveness Probe:** Checks whether the application is alive. If it fails repeatedly, Kubernetes restarts the container.
2. **Readiness Probe:** Checks whether the application is ready to receive traffic. If it fails, Kubernetes marks the Pod as not ready and stops routing Service traffic to it.
3. **Startup Probe:** Checks whether the application has started successfully, especially for slow-starting applications.

## 2. How Do We Implement Probes?

The application exposes health-check endpoints, for example:

| Endpoint | Purpose |
|---|---|
| `/health` | Checks whether the application is alive. |
| `/ready` | Checks whether the application is ready to receive traffic. |
| `/startup` | Checks whether the application has started successfully. |

In the Kubernetes Deployment YAML, we configure these endpoints under the container's:

- `livenessProbe`
- `readinessProbe`
- `startupProbe`

First, we expose health-check endpoints in our application. Then, we configure those endpoints in the Kubernetes Deployment YAML using HTTP GET probes.

Kubelet periodically checks these endpoints. Based on the response, Kubernetes either restarts the container, removes the Pod from Service traffic, or allows the application to complete its startup process.

## 3. At Which Level Are Probes Configured?

Probes are configured at the **container level** inside the Pod specification.

A Pod can have multiple containers, and each container can have its own:

- Liveness Probe.
- Readiness Probe.
- Startup Probe.

Kubelet uses these probes to monitor each container independently.

## 4. What Is a Liveness Probe in Kubernetes?

A Liveness Probe checks whether an application running inside a container is still alive and functioning properly.

If the application becomes unresponsive or gets stuck, Kubernetes automatically restarts that container after the configured failure threshold is reached.

### How Does It Work?

1. Kubelet periodically checks the application's health using the configured liveness probe.
2. It executes the configured health check, such as an HTTP request to `/health`.
3. If the application responds successfully, Kubernetes considers the container healthy.
4. If the probe fails repeatedly beyond the configured `failureThreshold`, Kubelet considers the container unhealthy.
5. Kubelet asks the container runtime to terminate the container.
6. The container is restarted according to the Pod's restart policy.

**Real-time example:** An application is running, but its internal process is stuck and cannot respond to requests. The Liveness Probe detects this condition and triggers a container restart.

## 5. What Is a Readiness Probe in Kubernetes?

A Readiness Probe checks whether an application running inside a container is ready to accept incoming traffic.

If the application is running but not ready to serve requests, Kubernetes marks the Pod as not ready and stops routing normal Service traffic to it.

### How Does It Work?

1. Kubelet periodically checks the application's readiness using the configured readiness probe.
2. It executes the configured health check, such as an HTTP request to `/ready`.
3. If the application responds successfully, Kubernetes considers the container ready.
4. If the probe fails repeatedly beyond the configured `failureThreshold`, Kubernetes marks the container as not ready.
5. The Pod's readiness condition becomes false, and its EndpointSlice endpoint is marked as not ready for normal Service traffic.
6. Once the readiness probe succeeds again, the Pod becomes ready and can receive Service traffic.

**Important:** Unlike a Liveness Probe, a Readiness Probe does not restart the container.

**Real-time example:** An application is running, but it is still loading data from the database. The Readiness Probe prevents traffic from reaching the application until it is ready.

## 6. What Is a Startup Probe in Kubernetes?

A Startup Probe checks whether an application inside a container has successfully started.

It is especially useful for applications that take a long time to start, such as Java Spring Boot applications.

Until the Startup Probe succeeds, Kubernetes does not execute the configured Liveness and Readiness Probes for that container.

### How Does It Work?

1. Kubelet periodically checks the application's startup status using the configured Startup Probe.
2. It executes the configured health check, such as an HTTP request to `/startup`.
3. If the application responds successfully, Kubernetes considers startup successful.
4. Once startup succeeds, Kubernetes starts executing the configured Liveness and Readiness Probes.
5. If the Startup Probe fails repeatedly beyond the configured `failureThreshold`, Kubelet considers the container unhealthy.
6. Kubelet terminates the container, and it is restarted according to the Pod's restart policy.

**Real-time example:** A Java application takes 60 seconds to initialize. A Startup Probe gives it sufficient time to start without allowing the Liveness Probe to restart it prematurely.

## 7. What Is the Difference Between All Three Probes?

| Probe | Purpose | What Happens on Failure? |
|---|---|---|
| Startup | Checks whether the application has started. | Container is terminated and restarted according to the restart policy. |
| Liveness | Checks whether the application is still alive. | Container is terminated and restarted according to the restart policy. |
| Readiness | Checks whether the application can accept traffic. | Pod is marked not ready and removed from normal Service traffic. |

**Easy way to remember:**

- Startup: Has my application started?
- Liveness: Is my application still alive?
- Readiness: Can my application handle incoming traffic?

## 8. What Are the Different Mechanisms Used to Implement Probes?

There are three common mechanisms:

### 1. HTTP GET

Kubelet sends an HTTP request to the application's health endpoint, such as `/health`.

If the server returns an HTTP status code between 200 and 399, the probe succeeds.

Example:

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
```

### 2. TCP Socket

Kubelet attempts to establish a TCP connection to the application's configured port.

If the connection succeeds, the probe passes.

Example:

```yaml
readinessProbe:
  tcpSocket:
    port: 8080
```

### 3. Exec Command

Kubelet executes a command inside the container.

If the command exits with status code `0`, the probe succeeds. A non-zero exit code indicates failure.

Example:

```yaml
livenessProbe:
  exec:
    command:
      - cat
      - /tmp/healthy
```

## 9. Will the Pod Be Deleted When a Liveness Probe or Startup Probe Fails?

No. A Liveness Probe or Startup Probe failure does not normally delete the entire Pod. It triggers termination and restart of the affected container.

### What Exactly Happens?

1. Kubelet detects consecutive probe failures beyond the configured `failureThreshold`.
2. Kubelet asks the container runtime to terminate the affected container.
3. The container runtime stops the container.
4. Based on the Pod's restart policy, Kubernetes restarts the container inside the same Pod.
5. The Pod remains managed by its controller, such as a Deployment.

**Important:** If the Pod has `restartPolicy: Never`, Kubernetes will not restart the terminated container. For Deployment-managed Pods, the restart policy is `Always`.

## 10. What Happens When a Readiness Probe Fails?

1. Kubelet detects repeated Readiness Probe failures.
2. The container continues running.
3. The Pod's Ready condition becomes false.
4. The EndpointSlice controller updates the endpoint readiness information.
5. Kubernetes Service traffic stops being routed to that unready Pod.
6. Once the Readiness Probe succeeds again, the Pod becomes ready and can receive traffic.

**Important:** Readiness Probe failure does not restart or delete the container.

## 11. What Are the Important Parameters Available in Probe Configuration?

| Parameter | Default | Meaning |
|---|---:|---|
| `initialDelaySeconds` | 0 | Delay before starting probe checks. |
| `periodSeconds` | 10 | Frequency of probe execution. |
| `timeoutSeconds` | 1 | Maximum time allowed for a probe to complete. |
| `successThreshold` | 1 | Number of consecutive successful checks required to consider the probe successful. |
| `failureThreshold` | 3 | Number of consecutive failures required to consider the probe failed. |
| `terminationGracePeriodSeconds` | Pod-level value | Grace period allowed for container termination after a probe-triggered restart, when overridden at probe level. |

### Explanation of Important Parameters

**initialDelaySeconds**

Specifies how long Kubelet waits after the container starts before performing the first probe.

**periodSeconds**

Specifies how frequently Kubelet performs the probe.

**timeoutSeconds**

Specifies how long Kubelet waits for the probe result before considering it a failure.

**successThreshold**

Specifies how many consecutive successful probe results are required to mark the probe successful.

**failureThreshold**

Specifies how many consecutive failures are required before Kubernetes considers the probe failed.

**terminationGracePeriodSeconds**

Specifies how long Kubernetes allows the container to terminate gracefully before forcefully stopping it. A probe-level value can override the Pod-level termination grace period.

## 12. What Is the Difference Between failureThreshold and successThreshold?

- `failureThreshold`: Number of consecutive failures required to consider a probe failed.
- `successThreshold`: Number of consecutive successes required to consider a probe successful.

Example:

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  failureThreshold: 3
  successThreshold: 2
```

The application must pass two consecutive readiness checks to become ready, while three consecutive failures cause it to become not ready.

**Important:** For Startup and Liveness Probes, `successThreshold` must be 1.

## 13. What Is the Relationship Between Startup, Liveness, and Readiness Probes?

When all three probes are configured:

1. Startup Probe executes first.
2. Until Startup Probe succeeds, Liveness and Readiness Probes are not executed.
3. Once Startup Probe succeeds, Liveness and Readiness Probes begin executing.
4. Liveness Probe monitors whether the application continues functioning.
5. Readiness Probe determines whether the application can receive traffic.

**Interview answer:** Startup Probe protects slow-starting applications, Liveness Probe detects applications that need restarting, and Readiness Probe controls whether an application receives traffic.

## 14. What Happens If We Configure Only a Liveness Probe?

If we configure only a Liveness Probe, Kubernetes can detect whether the application is alive and restart it when necessary.

However, Kubernetes will not have a separate application-level readiness check to determine whether the application is ready to receive traffic.

For production applications, using both Liveness and Readiness Probes is generally recommended. Startup Probe is useful when applications require additional startup time.

