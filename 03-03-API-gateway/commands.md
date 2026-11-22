# Kubernetes Gateway API and Envoy Gateway — Commands

## 1. Install Envoy Gateway Using Helm

Envoy Gateway publishes its Helm chart as an OCI chart in a container registry. It can be installed directly without adding a traditional Helm repository.

```bash
helm install eg \
  oci://docker.io/envoyproxy/gateway-helm \
  --version v1.10.0 \
  -n envoy-gateway-system \
  --create-namespace
```

**Explanation:**
- `eg`: Helm release name.
- `oci://docker.io/envoyproxy/gateway-helm`: OCI chart location.
- `--version v1.10.0`: Specifies the chart version.
- `-n envoy-gateway-system`: Specifies the namespace.
- `--create-namespace`: Creates the namespace if it does not exist.

## 2. Verify Envoy Gateway Installation

```bash
kubectl get pods -n envoy-gateway-system
# Lists Envoy Gateway controller Pods.

kubectl get deployments -n envoy-gateway-system
# Lists Deployments installed in the Envoy Gateway namespace.

kubectl get services -n envoy-gateway-system
# Lists Services in the Envoy Gateway namespace.

helm list -n envoy-gateway-system
# Lists Helm releases in the Envoy Gateway namespace.

helm status eg -n envoy-gateway-system
# Displays the status of the Envoy Gateway Helm release.
```

## 3. Uninstall Envoy Gateway

```bash
helm uninstall eg -n envoy-gateway-system
# Uninstalls the Envoy Gateway Helm release.

kubectl delete namespace envoy-gateway-system
# Deletes the namespace and its namespaced resources.
```

**Note:** Deleting the controller installation does not necessarily delete separately created GatewayClass, Gateway, or HTTPRoute resources. Delete those separately when required.

## 4. GatewayClass Commands

GatewayClass is a cluster-scoped resource.

```bash
kubectl get gatewayclass
# Lists all GatewayClasses in the cluster.

kubectl describe gatewayclass <gatewayclass-name>
# Displays detailed information about a specific GatewayClass.

kubectl get gatewayclass <gatewayclass-name> -o yaml
# Displays the GatewayClass configuration and status.

kubectl delete gatewayclass <gatewayclass-name>
# Deletes the specified GatewayClass.
```

Example:

```bash
kubectl get gatewayclass

kubectl describe gatewayclass eg

kubectl delete gatewayclass eg
```

### Check GatewayClass Status

Look for the `Accepted` condition:

```text
Accepted: True
```

If it is not accepted, check:
- Whether the Gateway API controller is installed and running.
- Whether `spec.controllerName` matches the controller's supported name.
- Whether the controller is configured to manage the GatewayClass.

**Important:** The Gateway API controller is installed as part of the Envoy Gateway installation. The GatewayClass resource is generally created separately using a YAML manifest.

## 5. Gateway Commands

```bash
kubectl get gateways
# Lists Gateways in the current namespace.

kubectl get gateway
# Short form for listing Gateways.

kubectl get gateways -A
# Lists Gateways across all namespaces.

kubectl describe gateway <gateway-name>
# Displays detailed Gateway information, listeners, conditions, and events.

kubectl describe gateway <gateway-name> -n <namespace>
# Describes a Gateway in the specified namespace.

kubectl get gateway <gateway-name> -o yaml
# Displays the Gateway configuration and status.

kubectl delete gateway <gateway-name>
# Deletes the specified Gateway.

kubectl delete gateway <gateway-name> -n <namespace>
# Deletes a Gateway from the specified namespace.
```

Example:

```bash
kubectl get gateways -A

kubectl describe gateway company-gateway

kubectl delete gateway company-gateway
```

## 6. Check Gateway Status

Important Gateway status fields and conditions:

| Field / Condition | Meaning |
|---|---|
| `Accepted` | Indicates whether the Gateway configuration was accepted by the controller. |
| `Programmed` | Indicates whether the Gateway's infrastructure has been successfully configured. |
| `Listeners` | Displays listener configuration and status. |
| `Attached Routes` | Number of routes attached to the Gateway. |
| `Addresses` | Addresses assigned to the Gateway, when available. |

Expected Gateway conditions:

```text
Accepted: True
Programmed: True
```

**Remember:**
- `Accepted: True` means the Gateway configuration was accepted.
- `Programmed: True` means the Gateway infrastructure has been programmed.

These are Gateway conditions, not conditions that you should expect to see on GatewayClass.

## 7. HTTPRoute Commands

```bash
kubectl get httproutes
# Lists HTTPRoutes in the current namespace.

kubectl get httproutes -A
# Lists HTTPRoutes across all namespaces.

kubectl describe httproute <route-name>
# Displays details of a specific HTTPRoute.

kubectl describe httproute <route-name> -n <namespace>
# Describes an HTTPRoute in the specified namespace.

kubectl get httproute <route-name> -o yaml
# Displays the HTTPRoute configuration and status.

kubectl delete httproute <route-name>
# Deletes the specified HTTPRoute.

kubectl delete httproute <route-name> -n <namespace>
# Deletes an HTTPRoute from the specified namespace.

kubectl delete -f httproute.yaml
# Deletes the HTTPRoute defined in the YAML file.
```

## 8. Check Gateway and HTTPRoute Status

```bash
kubectl describe gateway company-gateway
# Checks Gateway conditions and listener status.

kubectl describe httproute api-route
# Checks HTTPRoute conditions and attachment status.

kubectl get gateway company-gateway -o yaml
# Inspects Gateway status in YAML format.

kubectl get httproute api-route -o yaml
# Inspects HTTPRoute status in YAML format.
```

Important HTTPRoute conditions include:
- `Accepted`: Whether the route was accepted.
- `ResolvedRefs`: Whether the referenced resources, such as backend Services, were resolved successfully.

For a successfully attached route, look for `Accepted: True` and `ResolvedRefs: True`.

## 9. Inspect Envoy Proxy Resources

When a Gateway is created, Envoy Gateway normally provisions data-plane resources for it.

```bash
kubectl get pods -A
# Lists Pods across all namespaces.

kubectl get deployments -A
# Lists Deployments across all namespaces.

kubectl get services -A
# Lists Services across all namespaces.

kubectl get pods -n envoy-gateway-system
# Lists controller-related Pods.

kubectl get svc -n envoy-gateway-system
# Lists controller-related Services.
```

Find the generated Envoy Proxy Service:

```bash
kubectl get services -A | grep envoy
# Searches for Services with envoy in their names.
```

Inspect the generated Service:

```bash
kubectl describe service <generated-service-name> -n <namespace>
# Displays ports, selectors, and endpoints of the generated Service.
```

## 10. Port Forwarding to the Envoy Proxy Service

Example:

```bash
kubectl port-forward -n envoy-gateway-system \
  svc/envoy-default-company-gateway-73db4789 8080:80
```

**Explanation:**
- `-n envoy-gateway-system`: Namespace containing the generated Service in this example.
- `svc/`: Specifies a Kubernetes Service.
- `envoy-default-company-gateway-73db4789`: Generated Envoy Proxy Service name.
- `8080`: Local machine port.
- `80`: Service port.

The traffic flow is:

```text
Local Machine:8080
       |
       v
kubectl port-forward
       |
       v
Envoy Proxy Service:80
       |
       v
Envoy Proxy Pod
       |
       v
Backend Kubernetes Service
       |
       v
Application Pod
```

The generated Service's `targetPort` may be different from its Service port. Inspect the Service YAML to identify the actual target port.

## 11. Test Gateway API Routing

### Test Host-Based Routing

```bash
curl -i -H "Host: myapp.local" http://localhost:8080
# Sends a request with myapp.local as the HTTP Host header.
```

### Test Path-Based Routing

```bash
curl -i -H "Host: myapp.local" http://localhost:8080/api
# Tests routing for the /api path.
```

### Test Header-Based Routing

```bash
curl -i \
  -H "Host: myapp.local" \
  -H "x-user-group: beta" \
  http://localhost:8080/
# Tests routing using the x-user-group header.
```

`-i` displays response headers, and `-H` adds an HTTP request header.

## 12. Useful Troubleshooting Workflow

```bash
# 1. Check whether the Gateway API CRDs are available.
kubectl api-resources | grep -i gateway

# 2. Check whether the Gateway controller is running.
kubectl get pods -n envoy-gateway-system

# 3. Check GatewayClass.
kubectl get gatewayclass

# 4. Inspect GatewayClass.
kubectl describe gatewayclass eg

# 5. Check Gateway resources.
kubectl get gateways -A

# 6. Inspect Gateway status.
kubectl describe gateway company-gateway

# 7. Check HTTPRoutes.
kubectl get httproutes -A

# 8. Inspect HTTPRoute status.
kubectl describe httproute api-route

# 9. Check generated Envoy Proxy resources.
kubectl get pods,deployments,services -A | grep envoy

# 10. Test the application through the Gateway.
curl -i -H "Host: myapp.local" http://localhost:8080
```

## Important Reminders

- GatewayClass is cluster-scoped.
- Gateway and HTTPRoute are namespace-scoped.
- GatewayClass selects the controller implementation.
- Gateway defines the network entry point and listeners.
- HTTPRoute defines application routing rules.
- Envoy Gateway Controller manages the configuration and lifecycle of Envoy Proxy infrastructure.
- Envoy Proxy handles actual application traffic.
- `Accepted` and `Programmed` are different Gateway conditions.
- `ResolvedRefs` helps verify that HTTPRoute references are valid.
