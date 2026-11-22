# Kubernetes Ingress and Helm — Interview Questions and Answers

## 1. What Is Ingress in Kubernetes?

Ingress is a Kubernetes API resource that manages external HTTP and HTTPS access to Services running inside a Kubernetes cluster.

It acts as an entry point for incoming traffic and defines routing rules to forward requests to appropriate Services based on hostnames and URL paths.

Example use cases:
- Host-based routing.
- Path-based routing.
- HTTPS termination using TLS.
- Routing multiple applications through a common entry point.

**Important:** Creating an Ingress resource alone does not make it work. An Ingress Controller must be installed to implement the routing rules.

## 2. What Is an Ingress Controller?

An Ingress Controller is a component responsible for implementing Ingress rules and managing incoming HTTP and HTTPS traffic.

It:
- Receives incoming traffic through its network entry point.
- Watches Ingress resources through the Kubernetes API Server.
- Evaluates routing rules such as hostnames and URL paths.
- Forwards requests to the appropriate Kubernetes Services.

Examples include Traefik, F5 NGINX Ingress Controller, Kong, HAProxy, and Contour.

## 3. What Are the Popular Ingress Controllers?

Some commonly used Ingress Controllers are:

- **Traefik:** A modern reverse proxy and Ingress Controller with automatic service discovery and routing.
- **F5 NGINX Ingress Controller:** An Ingress Controller based on NGINX, maintained by F5.
- **Kong Ingress Controller:** Provides API gateway capabilities and traffic management.
- **HAProxy Kubernetes Ingress Controller:** Uses HAProxy for routing and load balancing.
- **Contour:** An Envoy-based Ingress Controller.

Note: The community-maintained Kubernetes `ingress-nginx` project was retired in March 2026. Do not confuse it with F5's separately maintained NGINX Ingress Controller.

## 4. What Is the Difference Between a Helm Chart, Repository, and Release?

**Repository (Repo):**
- A location that stores and distributes multiple Helm charts.
- Example: The Traefik Helm repository.

**Chart:**
- A package containing Kubernetes resource templates and default configuration values required to deploy an application.
- Example: `traefik/traefik`.

**Release:**
- An installed instance of a Helm chart in a Kubernetes cluster.
- Each installation is assigned a release name.
- Example: `traefik`.

In simple terms:
- Repository = Where charts are stored.
- Chart = What you install.
- Release = The installed instance of the chart.

## 5. In Which Namespace Can We Create an Ingress Resource?

An Ingress resource does not need to be created in the same namespace where the Ingress Controller is installed.

For example:
- Traefik Controller can run in the `traefik` namespace.
- The Ingress resource can be created in the `default` namespace.
- The backend Service and its Pods can also run in the `default` namespace.

**Important:** An Ingress resource references backend Services in its own namespace. Standard Ingress rules do not directly reference Services in another namespace.

The Ingress Controller can watch Ingress resources across multiple namespaces, depending on its configuration and permissions.

## 6. Why Do We Specify a Namespace When Port Forwarding to Ingress?

Example:

```bash
kubectl port-forward -n traefik svc/traefik 8080:80
```

We specify `-n traefik` because the Traefik Service is deployed in the `traefik` namespace.

Kubernetes resources are namespaced, so kubectl needs the correct namespace to locate the Service.

The command:
- `-n traefik`: Specifies the namespace.
- `svc/traefik`: Identifies the Traefik Service.
- `8080`: Local machine port.
- `80`: Service port.

## 7. Explain the Two Stages of Ingress Traffic Routing.

Ingress traffic routing involves two major stages.

### Stage 1: Get Traffic Into the Cluster

This is the responsibility of the Ingress Controller's Service or another configured network entry point.

The Service exposes the Ingress Controller so incoming traffic can reach its Pods.

### Stage 2: Route Traffic to the Correct Application

This is the responsibility of the Ingress Controller.

1. Traefik receives the incoming HTTP/HTTPS request.
2. It evaluates the configured Ingress rules.
3. It identifies the appropriate backend Service based on hostname and path.
4. The backend Service directs traffic to an eligible application Pod.

**Important:** The Traefik Service and application Service have different responsibilities.

- Traefik Service: Exposes the Ingress Controller.
- Application Service: Provides a stable endpoint for application Pods.

## 8. How Does Ingress Work in Production?

In production, an Ingress Controller typically runs as a Deployment with multiple Pods and has an associated Service.

A common architecture is:

1. A user accesses an application using a domain name.
2. DNS resolves the domain to the external IP of a Load Balancer.
3. The Load Balancer forwards traffic to the Ingress Controller's network entry point.
4. The Ingress Controller evaluates the hostname and path.
5. It forwards the request to the appropriate backend Service.
6. The backend Service routes traffic to an eligible application Pod.

The Ingress Controller's Service may use `LoadBalancer`, `NodePort`, or `ClusterIP`, depending on the infrastructure and network design.

In cloud environments, a cloud load balancer can provide the external entry point. In on-premises environments, solutions such as MetalLB or an external load balancer can provide this functionality.

## 9. If DNS Resolution Happens Through `/etc/hosts`, What Is the Purpose of the Hostname?

The `/etc/hosts` file provides a local hostname-to-IP mapping.

For example:

```text
127.0.0.1 shop.local
```

When we access:

```text
http://shop.local:8080
```

The process is:

1. The operating system resolves `shop.local` to `127.0.0.1` using the hosts file.
2. The browser connects to localhost on port `8080`.
3. The port-forwarding process forwards the traffic to the Traefik Service.
4. The original HTTP Host header contains `shop.local`.
5. Traefik evaluates the hostname against its Ingress rules.
6. The request is forwarded to the appropriate backend Service.

**Important:** DNS resolution determines where the connection goes. The hostname in the HTTP Host header determines which hostname-based Ingress rule matches.

The hostname is therefore still important even when `/etc/hosts` is used instead of an external DNS server.

## 10. What Is the URL Format Used for Path-Based Routing?

The general URL structure is:

```text
scheme://hostname:port/path
```

Example:

```text
http://shop.local:8080/api
```

Components:

- `http`: Scheme or protocol.
- `shop.local`: Hostname.
- `8080`: Port.
- `/api`: URL path.

In path-based routing, the Ingress Controller evaluates the URL path and forwards the request to the corresponding backend Service.

## 11. What Is the Difference Between Host-Based and Path-Based Routing?

**Host-based routing:**

Routes traffic based on the hostname.

Example:

```text
shop.local       -> frontend-service
api.shop.local   -> backend-service
```

**Path-based routing:**

Routes traffic based on the URL path.

Example:

```text
shop.local/      -> frontend-service
shop.local/api   -> backend-service
```

Both approaches can be configured together in the same Ingress resource.

## 12. What Is an IngressClass?

IngressClass identifies the Ingress Controller implementation responsible for handling an Ingress resource.

Example:

```yaml
spec:
  ingressClassName: traefik
```

Here, `traefik` identifies the IngressClass that the controller is configured to handle.

A cluster can have multiple Ingress Controllers, each associated with a different IngressClass.

## 13. What Is the Difference Between an Ingress Resource and an Ingress Controller?

| Ingress Resource | Ingress Controller |
|---|---|
| Defines HTTP/HTTPS routing rules. | Implements the routing rules. |
| Created using a YAML manifest. | Installed as a running component. |
| Specifies hostnames, paths, and backend Services. | Watches Ingress resources and routes traffic. |
| Does not route traffic by itself. | Handles incoming traffic and forwards requests. |

**Interview answer:** An Ingress resource defines how traffic should be routed, while an Ingress Controller implements those rules and forwards traffic to the appropriate Services.

How to configure the default bckend/ service in the ingress? 
A default route (also called a catch-all route) handles incoming requests that do not match any explicitly configured Ingress host or path rule. Kubernetes Ingress supports a field called defaultBackend.
spec:
  ingressClassName: traefik

  defaultBackend:
    service:
      name: default-service
      port:
        number: 80

  rules:

  - rules = Explicit routing.
  - defaultBackend = Fallback routing.
  - Ingress Controller = Implements the routing behaviour.