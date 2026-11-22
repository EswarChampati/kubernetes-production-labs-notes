# Kubernetes Services and DNS — Interview Questions and Answers

## 1. What Problem Does a Service Solve Compared with a Deployment?

Pods are temporary and can be deleted, recreated, or rescheduled. Their IP addresses may change, so applications should not depend directly on individual Pod IPs.

A Kubernetes Service provides a stable virtual IP address and DNS name for accessing a group of backend Pods. It routes traffic to eligible endpoints without requiring clients to track changing Pod IP addresses.

## 2. How Does a Kubernetes Service Find Pods and Route Traffic?

A Service uses a label selector to identify matching Pods.

1. The Service selector matches Pod labels.
2. The EndpointSlice controller maintains EndpointSlices for the Service's eligible endpoints.
3. The Kubernetes networking data plane uses Service and endpoint information to forward traffic.
4. When Pods change or become unready, endpoint information is updated accordingly.

The exact forwarding implementation depends on the cluster's networking configuration.

## 3. What Is the EndpointSlice Controller?

The EndpointSlice controller watches Services and Pods through the Kubernetes API Server.

It identifies eligible backend Pods using Service selectors and maintains EndpointSlices containing endpoint information, including addresses, ports, and readiness-related conditions.

When Pods are created, deleted, replaced, or change readiness, the controller updates the relevant EndpointSlices. The networking data plane uses this information to route traffic appropriately.

## 4. What Is the Difference Between Endpoints and EndpointSlices?

- **Endpoints:** The older Kubernetes API resource for representing Service backend addresses.
- **EndpointSlices:** The newer, more scalable API resource that organizes Service endpoints into manageable groups.

EndpointSlices improve scalability for Services with many backend endpoints and provide additional endpoint metadata.

## 5. What Is the Syntax of `kubectl port-forward`?

The general syntax is:

```bash
kubectl port-forward <resource-type>/<resource-name> <local-port>:<remote-port>
```

Examples:

| Resource | Example | Purpose |
|---|---|---|
| Pod | `kubectl port-forward pod/my-pod 8080:80` | Access a specific Pod. |
| Deployment | `kubectl port-forward deployment/nginx-deployment 8080:80` | Access a Pod selected through the Deployment. |
| Service | `kubectl port-forward service/backend 8080:80` | Access an application through its Service. |
| StatefulSet | `kubectl port-forward statefulset/my-db 5432:5432` | Access a database Pod managed by a StatefulSet. |
| ReplicaSet | `kubectl port-forward replicaset/my-rs 8080:80` | Access a Pod managed by a ReplicaSet. |

Port forwarding provides temporary access through the local machine. It does not create an externally exposed Service.

## 6. Where Does the Default NGINX Web Page Reside?

The default NGINX HTML page is commonly located at:

```text
/usr/share/nginx/html/index.html
```

This is the default document path in standard NGINX container images. Custom images or configurations may use a different document root.

## 7. What Is the Difference Between `containerPort` and `hostPort` in a Kind Configuration?

In a Pod manifest:

```yaml
ports:
  - containerPort: 443
    hostPort: 443
```

- `containerPort` declares the port associated with the container.
- `hostPort` maps port 443 on the Kubernetes node to port 443 in the Pod's network namespace.

In Kind, the Kubernetes nodes themselves are Docker containers. Therefore, `hostPort` refers to the Kubernetes node's network namespace, not directly to your laptop.

To expose an Ingress controller through your laptop, you can configure Kind's `extraPortMappings`:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30443
        hostPort: 443
        listenAddress: "127.0.0.1"
        protocol: TCP
```

Here, laptop port 443 maps to port 30443 on the Kind node. Your Ingress controller must also be configured to receive traffic on that node port.

## 8. How Do You Apply Changes to a Kind Cluster Configuration?

Kind's node topology and `extraPortMappings` are generally established when the cluster is created. To change them, recreate the cluster with the updated configuration.

```bash
kind delete cluster --name k8s-lab

kind create cluster --name k8s-lab --config cluster.yaml
```

**Important:** Deleting the cluster removes its cluster state and workloads. Save any required manifests and data before doing this.

## 9. What Is ClusterIP?

ClusterIP is the default Kubernetes Service type. It assigns a stable virtual IP address used to access the Service from within the cluster.

Applications can access a ClusterIP Service using its IP address or DNS name without depending on individual Pod IP addresses.

## 10. How Can You Access a ClusterIP Service?

From a Pod inside the cluster:

```bash
curl http://<service-ip>:<service-port>

curl http://<service-name>:<service-port>

curl http://<service-name>.<namespace>.svc.cluster.local:<service-port>
```

From your local machine, use port forwarding:

```bash
kubectl port-forward service/<service-name> 8080:<service-port>
```

Then open `http://localhost:8080`.

**Key point:** ClusterIP is internal by default. Port forwarding gives temporary local access without exposing the Service externally.

## 11. What Is NodePort, and Where Is It Used?

NodePort is a Kubernetes Service type that exposes a Service on a specific port across cluster nodes.

The default NodePort allocation range is typically `30000–32767`, unless the cluster is configured differently.

Clients can access the application using:

```text
http://<node-ip>:<node-port>
```

Kubernetes networking forwards the traffic to an eligible backend Pod.

Common use cases include local development, testing, and environments where an external load balancer is unavailable.

## 12. Explain the Architecture of a NodePort Service.

A ClusterIP Service is normally accessible only from within the cluster. NodePort adds an entry point through a port on cluster nodes.

The traffic flow is:

1. A client connects to `<NodeIP>:<NodePort>`.
2. The node's Kubernetes networking data plane processes the traffic.
3. The Service forwards traffic to an eligible backend endpoint.
4. The application receives the connection on its target port.

The EndpointSlice controller maintains backend endpoint information. The networking data plane uses that information to route traffic.

## 13. Does NodePort Open on the Control Plane or Worker Nodes?

A NodePort Service is generally accessible through the configured NodePort on the IP addresses of cluster nodes, including control-plane and worker nodes, subject to network configuration and restrictions.

The same NodePort is used across the nodes. Traffic can then be forwarded to eligible backend Pods, which may run on a different node.

## 14. How Can You Access an Application Using Different Kubernetes Networking Methods?

### ClusterIP

From within the cluster:

```bash
curl http://<service-ip>:<service-port>
curl http://<service-name>:<service-port>
curl http://<service-name>.<namespace>.svc.cluster.local:<service-port>
```

### NodePort

From a client that can reach the node:

```bash
curl http://<node-ip>:<node-port>
```

### Kind Host Port Mapping

If the Kind node's NodePort has been mapped to a local host port:

```bash
curl http://localhost:<host-port>
```

For example, if host port 8080 maps to NodePort 30080:

```bash
curl http://localhost:8080
```

### Port Forwarding

While `kubectl port-forward` is running:

```bash
curl http://localhost:8080
```

Remember that localhost refers to the machine where the port-forwarding client runs. In a remote shell or container, that may not be your laptop.

## 15. Can We Specify a NodePort for a LoadBalancer Service?

Yes. A LoadBalancer Service can specify `nodePort` when NodePort allocation is enabled.

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

The specified NodePort must be available and within the cluster's configured NodePort range.

Kubernetes may use NodePorts as part of the implementation of a LoadBalancer Service. Some environments support disabling NodePort allocation for LoadBalancer Services, so behavior depends on the cluster configuration and implementation.
