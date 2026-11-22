# Kubernetes Gateway API — Understanding and YAML Manifests

## 1. What Is Gateway API?

Gateway API is a Kubernetes API project that provides a standardized way to manage network traffic entering and moving through a Kubernetes cluster.

It introduces separate resources for managing infrastructure and application routing.

The three main resources are:

1. **GatewayClass:** Defines which Gateway controller implementation manages the Gateway.
2. **Gateway:** Defines the network entry point and its listeners.
3. **HTTPRoute:** Defines how incoming HTTP requests are routed to backend Services.

### Gateway API Architecture

```text
                External Client
                       |
                       v
                  Gateway API
                       |
                 GatewayClass
                       |
                       v
                    Gateway
                       |
                  HTTPRoute
                       |
                       v
                Backend Service
                       |
                       v
                  Application Pod
```

The Gateway API controller watches these resources and configures the data plane to implement the requested routing.

---

## 2. GatewayClass YAML

### gatewayclass.yaml

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass

metadata:
  name: eg

spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
```

### Line-by-Line Explanation

| Field | Explanation |
|---|---|
| `apiVersion` | Identifies the Gateway API version used by the resource. |
| `kind` | Identifies the resource as a GatewayClass. |
| `metadata.name` | Specifies the name of the GatewayClass. |
| `controllerName` | Identifies the Gateway controller responsible for managing this class. |

### Important Points

- GatewayClass is a cluster-scoped resource.
- It does not belong to any namespace.
- `controllerName` must match the controller name supported by the installed Gateway implementation.
- Different implementations use their own controller names.

Example:

```yaml
controllerName: gateway.envoyproxy.io/gatewayclass-controller
```

The above controller name is for Envoy Gateway.

### GatewayClass Status

After creating the GatewayClass, check its status:

```bash
kubectl describe gatewayclass eg
```

Look for the `Accepted` condition.

```text
Accepted: True
```

This indicates that the controller accepted the GatewayClass configuration.

---

## 3. Gateway YAML

### gateway.yaml

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway

metadata:
  name: company-gateway
  namespace: default

spec:
  gatewayClassName: eg

  listeners:
    - name: http
      protocol: HTTP
      port: 80

      allowedRoutes:
        namespaces:
          from: All
```

### Line-by-Line Explanation

| Field | Explanation |
|---|---|
| `apiVersion` | Identifies the Gateway API version. |
| `kind` | Identifies the resource as a Gateway. |
| `metadata.name` | Name assigned to the Gateway. |
| `metadata.namespace` | Namespace in which the Gateway is created. |
| `gatewayClassName` | References the GatewayClass responsible for managing this Gateway. |
| `listeners` | Defines how the Gateway accepts incoming traffic. |
| `name` | Name assigned to the listener. |
| `protocol` | Specifies the protocol accepted by the listener. |
| `port` | Specifies the port on which the listener accepts traffic. |
| `allowedRoutes` | Defines which routes can attach to the listener. |
| `namespaces.from` | Controls which namespaces are allowed to attach routes. |

### Understanding Listener Protocols

Common Gateway API listener protocols include:

- `HTTP` – Accepts HTTP traffic.
- `HTTPS` – Accepts HTTPS traffic.
- `TLS` – Accepts TLS traffic.
- `TCP` – Accepts TCP traffic.
- `UDP` – Accepts UDP traffic.

Support depends on the Gateway API version, implementation, and supported features.

### Understanding allowedRoutes

`allowedRoutes` controls which namespaces can attach their routes to a Gateway listener.

There are three important options:

**1. All**

```yaml
allowedRoutes:
  namespaces:
    from: All
```

Allows routes from all namespaces to attach, subject to other listener and route compatibility requirements.

**2. Same**

```yaml
allowedRoutes:
  namespaces:
    from: Same
```

Allows routes only from the same namespace as the Gateway.

**3. Selector**

```yaml
allowedRoutes:
  namespaces:
    from: Selector
    selector:
      matchLabels:
        environment: production
```

Allows routes only from namespaces matching the specified label selector.

Example namespace:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    environment: production
```

Now routes in the `production` namespace can attach to the Gateway listener, subject to the other attachment rules.

### Important Gateway Points

- Gateway is a namespace-scoped resource.
- Gateway references a cluster-scoped GatewayClass.
- A Gateway can have multiple listeners.
- Each listener can have different ports, protocols, and hostname restrictions.
- The Gateway API controller provisions or configures the required data-plane infrastructure.

---

## 4. HTTPRoute YAML

### httproute.yaml

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute

metadata:
  name: api-route
  namespace: default

spec:
  parentRefs:
    - name: company-gateway

  hostnames:
    - myapp.local

  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api

      backendRefs:
        - name: api-service
          port: 80
```

### Line-by-Line Explanation

| Field | Explanation |
|---|---|
| `apiVersion` | Identifies the Gateway API version. |
| `kind` | Identifies the resource as an HTTPRoute. |
| `metadata.name` | Name of the HTTPRoute resource. |
| `metadata.namespace` | Namespace in which the HTTPRoute is created. |
| `parentRefs` | References the Gateway to which this route should attach. |
| `name` | Name of the parent Gateway. |
| `hostnames` | Defines the hostnames that the route should match. |
| `rules` | Contains the routing rules. |
| `matches` | Defines the conditions that incoming requests must satisfy. |
| `path` | Specifies URL path matching conditions. |
| `type` | Defines the path matching strategy. |
| `value` | Specifies the path value to match. |
| `backendRefs` | Defines the backend resources that receive the traffic. |
| `name` | Name of the backend Service. |
| `port` | Service port to which the traffic is forwarded. |

### Understanding parentRefs

```yaml
parentRefs:
  - name: company-gateway
```

This connects the HTTPRoute to the Gateway named `company-gateway`.

Since the Gateway is in the same namespace as this HTTPRoute, we do not need to specify its namespace.

If the Gateway is in another namespace, we can specify it:

```yaml
parentRefs:
  - name: company-gateway
    namespace: gateway-system
```

The Gateway listener must also allow routes from the HTTPRoute's namespace.

### Understanding hostnames

```yaml
hostnames:
  - myapp.local
```

Defines the hostname that incoming requests must match.

Multiple hostnames can be specified:

```yaml
hostnames:
  - myapp.local
  - api.myapp.local
```

Requests matching these hostnames can be routed using the same HTTPRoute rules.

### Understanding backendRefs

```yaml
backendRefs:
  - name: api-service
    port: 80
```

- `name`: Backend Kubernetes Service name.
- `port`: Service port, not the Pod's container port.

By default, backend Service references are expected to be in the same namespace as the HTTPRoute unless a supported cross-namespace reference mechanism is configured.

---

## 5. Traefik Ingress vs. Envoy Gateway

| Traefik Ingress | Envoy Gateway |
|---|---|
| Installing Traefik creates its controller/proxy Deployment and Pods. | Installing Envoy Gateway creates its controller Deployment and Pod. |
| Installing Traefik normally creates its Service. | Installing Envoy Gateway creates controller-related resources. |
| Creating Ingress adds routing rules to Traefik. | Creating Gateway normally triggers Envoy Proxy infrastructure provisioning. |
| Controller and proxy commonly run in the same Traefik process. | Controller and Envoy Proxy are separate components. |
| Traefik handles incoming traffic. | Envoy Proxy handles incoming traffic. |

### Traefik Flow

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
Traefik Controller processes Ingress rules
      |
      v
Routing configuration updated
      |
      v
Traffic forwarded to Backend Service
```

### Envoy Gateway Flow

```text
Install Envoy Gateway
      |
      v
Envoy Gateway Controller Deployment + Pod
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
Controller configures Envoy Proxy
      |
      v
Traffic forwarded to Backend Service
```

**Important distinction:**

- The Envoy Gateway Controller manages configuration and infrastructure.
- Envoy Proxy is responsible for handling actual application traffic.
- The controller communicates with the Envoy Proxy data plane to configure its routing behavior.

---

## 6. Envoy Gateway Helm Chart

Envoy Gateway publishes its Helm chart as an OCI (Open Container Initiative) chart in a container registry.

It is not necessary to add it as a traditional Helm repository.

Helm supports installing charts directly from OCI registries.

### Installation

```bash
helm install eg \
  oci://docker.io/envoyproxy/gateway-helm \
  --version v1.10.0 \
  -n envoy-gateway-system \
  --create-namespace
```

### Understanding the Command

| Part | Explanation |
|---|---|
| `helm install` | Installs a Helm chart. |
| `eg` | Helm release name. |
| `oci://` | Indicates an OCI chart registry. |
| `docker.io` | Container registry hosting the chart. |
| `envoyproxy/gateway-helm` | Chart repository path. |
| `--version` | Specifies the chart version. |
| `-n` | Specifies the namespace. |
| `--create-namespace` | Creates the namespace if it does not exist. |

The installation creates the Envoy Gateway controller and its required supporting resources.

The GatewayClass and Gateway resources are then configured separately, unless they are supplied through additional installation configuration.

---

## 7. Path-Based Routing

Path-based routing forwards requests to different backend Services based on the URL path.

Example:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute

metadata:
  name: path-based-route
  namespace: default

spec:
  parentRefs:
    - name: company-gateway

  hostnames:
    - myapp.local

  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /app1
      backendRefs:
        - name: app-v1-svc
          port: 80

    - matches:
        - path:
            type: PathPrefix
            value: /app2
      backendRefs:
        - name: app-v2-svc
          port: 80
```

### Traffic Flow

```text
                  myapp.local
                       |
                 Company Gateway
                       |
                    HTTPRoute
                       |
              +--------+--------+
              |                 |
           /app1              /app2
              |                 |
              v                 v
        app-v1-svc          app-v2-svc
              |                 |
              v                 v
        Application v1     Application v2
```

Example requests:

```text
http://myapp.local/app1
    -> app-v1-svc

http://myapp.local/app2
    -> app-v2-svc
```

---

## 8. Header-Based Routing

Header-based routing forwards requests based on HTTP request headers.

Example:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute

metadata:
  name: header-based-route
  namespace: default

spec:
  parentRefs:
    - name: company-gateway

  hostnames:
    - myapp.local

  rules:
    - matches:
        - headers:
            - name: x-user-group
              value: beta
          path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: app-v3-svc
          port: 80

    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: app-v1-svc
          port: 80
```

### How It Works

**Request 1:**

```bash
curl -H "Host: myapp.local" \
     -H "x-user-group: beta" \
     http://localhost:8080/
```

Traffic goes to:

```text
app-v3-svc
```

**Request 2:**

```bash
curl -H "Host: myapp.local" \
     http://localhost:8080/
```

Traffic goes to:

```text
app-v1-svc
```

The first rule matches requests with the `x-user-group: beta` header. The second rule acts as the fallback for other requests.

---

## 9. Important Gateway API Conditions

### Gateway Conditions

| Condition | Meaning |
|---|---|
| `Accepted` | The Gateway configuration has been accepted by the controller. |
| `Programmed` | The Gateway infrastructure has been successfully programmed. |

Expected:

```text
Accepted: True
Programmed: True
```

### HTTPRoute Conditions

| Condition | Meaning |
|---|---|
| `Accepted` | The HTTPRoute has been accepted by the Gateway. |
| `ResolvedRefs` | Referenced resources, such as backend Services, have been resolved successfully. |

Expected:

```text
Accepted: True
ResolvedRefs: True
```

**Remember:**

- GatewayClass has an `Accepted` condition.
- Gateway commonly has `Accepted` and `Programmed` conditions.
- HTTPRoute commonly has `Accepted` and `ResolvedRefs` conditions.

Check the actual status and reason fields because they help identify why a resource was rejected or not programmed.
