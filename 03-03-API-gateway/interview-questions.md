# Kubernetes Gateway API — Interview Questions and Answers

## 1. What Problems Does Ingress Have?

Kubernetes Ingress provides basic HTTP and HTTPS routing, but it has limitations when implementing advanced traffic management and separating responsibilities.

Common limitations:

| Limitation | Explanation |
|---|---|
| Limited advanced load balancing | No portable standard for features such as weighted traffic splitting and traffic mirroring. |
| Controller-specific annotations | Different Ingress Controllers use different annotations and extensions. |
| No clear separation of responsibilities | Platform engineers and application developers do not have a standardized separation of resource ownership. |
| Mixed configuration responsibilities | Infrastructure entry-point and application routing concerns are combined in Ingress resources. |
| Limited portability | Moving between different controllers can require configuration changes. |

Gateway API addresses many of these limitations through a more extensible and role-oriented resource model.

## 2. What Is Gateway API?

Gateway API is a Kubernetes API project that provides a standardized and extensible way to manage network traffic entering and moving through a Kubernetes cluster.

It introduces resources such as:

- GatewayClass
- Gateway
- HTTPRoute
- GRPCRoute
- TCPRoute
- TLSRoute
- UDPRoute

It provides better separation of responsibilities and supports more advanced traffic-routing capabilities than the original Ingress API.

## 3. What Are the Main Gateway API Resources and Who Owns Them?

| Resource | Responsibility | Typical owner |
|---|---|---|
| GatewayClass | Selects the Gateway controller implementation. | Platform team |
| Gateway | Defines listeners, ports, protocols, and network entry-point configuration. | Platform team |
| HTTPRoute | Defines HTTP routing rules and backend destinations. | Application team |

This separation allows platform engineers to manage infrastructure while application teams manage their own application routing.

## 4. What Advanced Features Does Gateway API Support?

Gateway API provides standardized routing features and extension points for advanced traffic management.

| Capability | Purpose |
|---|---|
| Weighted routing | Distributes traffic between backend versions using specified weights. |
| Canary deployment | Gradually introduces a new application version. |
| Traffic mirroring | Copies production traffic to another backend for testing. |
| Header-based routing | Routes requests based on HTTP headers. |
| URL rewriting | Modifies the incoming URL before forwarding it. |
| Request/response header modification | Adds, removes, or modifies HTTP headers. |
| Rate limiting | Restricts request rates using implementation-specific policies or extensions. |
| Authentication | Validates users before forwarding requests using supported policies or extensions. |

**Important:** Not every capability is supported by every Gateway API implementation. Some features are core API functionality, while others depend on extended support or implementation-specific policies.

## 5. What Is North-South Traffic, and How Is It Different from East-West Traffic?

| Comparison | North-South Traffic | East-West Traffic |
|---|---|---|
| Meaning | Traffic entering or leaving the cluster. | Traffic between internal workloads. |
| Communication | External client ↔ Kubernetes cluster. | Pod/Service ↔ Pod/Service. |
| Example | Browser → Application. | Frontend → Backend. |
| Direction | Inbound and outbound. | Internal communication. |
| Common components | LoadBalancer, Ingress Controller, Gateway API. | Kubernetes Services, CNI, NetworkPolicies, Service Mesh. |
| Main concern | External access, TLS, routing, and security. | Internal connectivity, service discovery, and security. |
| Security | Firewalls, WAF, TLS, and authentication. | NetworkPolicies, mTLS, and service-to-service authorization. |

## 6. What Are Annotations in Kubernetes?

Annotations are key-value pairs used to attach additional metadata to Kubernetes resources.

They are commonly used by:
- Controllers.
- Monitoring tools.
- External integrations.
- Automation systems.

Example:

```yaml
metadata:
  annotations:
    description: "Production application"
    owner: "platform-team"
```

Annotations can also carry configuration hints interpreted by specific controllers.

## 7. What Is the Difference Between Labels and Annotations?

- **Labels:** Used to identify, group, and select Kubernetes resources.
- **Annotations:** Used to store additional metadata or configuration information.

Example:

```yaml
metadata:
  labels:
    app: nginx
  annotations:
    description: "Nginx application"
```

A selector can match labels, but Kubernetes selectors do not use annotations.

## 8. What Are Popular Gateway API Implementations?

### 1. Envoy Gateway

An open-source Kubernetes Gateway API implementation that uses Envoy Proxy as its data plane and supports advanced traffic management.

**Interview answer:** Envoy Gateway provides Kubernetes-native traffic management using Envoy Proxy.

### 2. Kong Gateway

A feature-rich API gateway offering authentication, rate limiting, API security, plugins, and API lifecycle management.

**Interview answer:** Kong is an API gateway known for its extensive plugin ecosystem and API management capabilities.

### 3. NGINX Gateway Fabric

An NGINX-based implementation of Kubernetes Gateway API for HTTP, TCP, and UDP traffic management, depending on supported features.

**Interview answer:** NGINX Gateway Fabric implements Kubernetes Gateway API using NGINX as its data plane.

### 4. Traefik Proxy

A cloud-native reverse proxy and load balancer supporting Kubernetes Ingress and Gateway API.

**Interview answer:** Traefik provides dynamic routing and service discovery for Kubernetes workloads.

### 5. Istio

A service mesh that provides secure service-to-service communication, traffic management, observability, and ingress gateway capabilities.

**Interview answer:** Istio manages microservice communication using traffic policies, mTLS, and Envoy-based proxies.

### 6. HAProxy

A high-performance load balancer and reverse proxy with Kubernetes Ingress and Gateway API implementations.

**Interview answer:** HAProxy provides high-performance Layer 4 and Layer 7 load balancing for Kubernetes applications.

## 9. What Is the Difference Between a Controller and a Proxy?

**Controller:**
- Watches Kubernetes resources through the API Server.
- Observes changes in GatewayClass, Gateway, and Route resources.
- Translates Kubernetes configuration into proxy configuration.
- Manages or updates the data-plane infrastructure.

**Proxy:**
- Receives actual network traffic.
- Evaluates routing configuration.
- Forwards requests to backend applications.
- Handles traffic processing such as TLS termination and load balancing.

**Interview answer:** A controller manages and configures the routing infrastructure, whereas a proxy handles actual network traffic and forwards it to backend applications.

## 10. Does Installing Traefik Create a Service and Proxy Pod?

Yes. When Traefik is installed as an Ingress Controller using Helm, the chart typically creates:

- **Traefik Deployment and Pods:** Run the Traefik application, which handles controller functionality and reverse-proxy traffic.
- **Traefik Service:** Provides a stable network entry point to the Traefik Pods.
- **RBAC resources:** Allow Traefik to watch Kubernetes resources.
- **Configuration resources:** Provide the necessary configuration for routing.

Traefik commonly combines controller and proxy responsibilities in the same running application.

## 11. Does Creating a Gateway Create an Envoy Proxy Pod?

Installing Envoy Gateway using Helm installs the Gateway API controller. It does not automatically mean that an Envoy Proxy Pod is created for every Gateway.

When you create a Gateway referencing an Envoy Gateway-managed GatewayClass, the controller typically provisions and manages:

- **Envoy Proxy Deployment and Pod(s):** Handle actual incoming network traffic.
- **Envoy Proxy Service:** Provides a network entry point to the Envoy Proxy Pods.

The exact generated resources and their names depend on the implementation and configuration.

### Traefik vs. Envoy Gateway

| Traefik Ingress | Envoy Gateway |
|---|---|
| Installing Traefik creates its controller/proxy Deployment and Pods. | Installing Envoy Gateway creates its controller Deployment and Pod. |
| Installing Traefik normally creates its Service. | Installing Envoy Gateway creates controller-related resources. |
| Creating an Ingress adds routing configuration to Traefik. | Creating a Gateway normally triggers provisioning of Envoy Proxy infrastructure. |
| Controller and proxy functionality commonly run in the same Traefik process. | Controller and Envoy Proxy are separate components. |

Simplified flows:

**Traefik:**

```text
Install Traefik
      |
      v
Traefik Deployment + Pod + Service
      |
      v
Create Ingress
      |
      v
Traefik updates routing configuration
      |
      v
Traffic reaches backend Service
```

**Envoy Gateway:**

```text
Install Envoy Gateway
      |
      v
Controller Deployment + Pod
      |
      v
Create GatewayClass
      |
      v
Create Gateway
      |
      v
Controller provisions Envoy Proxy
      |
      v
Envoy Proxy Deployment + Pod + Service
      |
      v
Create HTTPRoute
      |
      v
Traffic reaches backend Service
```

## 12. Explain GatewayClass.

GatewayClass is a cluster-scoped Kubernetes Gateway API resource that defines which Gateway controller implementation should manage a Gateway.

It specifies the controller responsible for managing Gateways associated with that class.

Example:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: eg
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
```

**Interview answer:** GatewayClass identifies the Gateway controller implementation responsible for managing Gateway resources. It is cluster-scoped and is not associated with a namespace.

## 13. Explain Gateway.

Gateway is a Kubernetes Gateway API resource that defines the actual network entry point through which traffic enters the cluster.

It specifies:
- Which GatewayClass should manage it.
- Which ports should accept traffic.
- Which protocols should be used.
- Which hostnames should be accepted.
- Which routes are allowed to attach.

**Interview answer:** Gateway defines the network entry point and its listeners, including ports, protocols, hostnames, and route attachment rules.

## 14. Explain HTTPRoute.

HTTPRoute is a Gateway API resource that defines how incoming HTTP and HTTPS requests should be routed to backend Kubernetes Services.

It supports routing based on:
- Hostnames.
- URL paths.
- HTTP headers.
- Query parameters.
- Backend Service references.
- Traffic weights.

**Interview answer:** HTTPRoute defines application-level HTTP routing rules and specifies which backend Services should receive incoming requests.

## 15. What Is the Difference Between Cluster-Scoped and Namespace-Scoped Resources?

**Cluster-scoped resources:**
- Exist at the Kubernetes cluster level.
- Are not associated with any namespace.
- Managed independently of namespace boundaries.

Examples:
- Node
- PersistentVolume
- StorageClass
- ClusterRole
- GatewayClass

**Namespace-scoped resources:**
- Belong to a particular namespace.
- Can have resources with the same name in different namespaces.

Examples:
- Pod
- Deployment
- Service
- ConfigMap
- Secret
- Gateway
- HTTPRoute

## 16. Why Do We Have Two Deployments and Two Services in Envoy Gateway?

When Envoy Gateway is installed and a Gateway is created, you may see two sets of Deployments and Services.

| Resource | Created when | Responsibility |
|---|---|---|
| Envoy Gateway Deployment | Helm installation | Runs the Envoy Gateway controller. |
| Envoy Gateway Service | Helm installation | Provides controller-related network endpoints. |
| Envoy Proxy Deployment | Gateway provisioning | Runs Envoy Proxy data-plane Pods. |
| Envoy Proxy Service | Gateway provisioning | Exposes the Envoy Proxy data plane to incoming traffic to actaul backend service. |

### Why are they separate?

The controller and proxy have different responsibilities:

- Envoy Gateway Controller watches Kubernetes Gateway API resources and manages proxy configuration.
- Envoy Proxy handles actual incoming traffic and forwards it to backend applications.

Separating them allows the control-plane and data-plane components to be managed independently.