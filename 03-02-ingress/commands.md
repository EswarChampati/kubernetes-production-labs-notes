# Kubernetes Ingress and Helm — Commands

## 1. Add the Traefik Helm Repository

```bash
helm repo add traefik https://traefik.github.io/charts
# Adds the official Traefik Helm chart repository.
# 'traefik' is the local repository alias.

helm repo list
# Lists all configured Helm repositories.

helm repo update
# Refreshes chart metadata for all configured repositories.

helm repo update traefik
# Refreshes chart metadata for the specified repository.

helm search repo traefik/traefik
# Searches local repository metadata for the Traefik chart.

helm search repo traefik/traefik --versions
# Lists all available chart versions in the local repository metadata.
```

## 2. Install Traefik Using Helm

### Option 1: Create Namespace Separately

```bash
kubectl create namespace traefik
# Creates the traefik namespace.

helm install traefik traefik/traefik \
  --namespace traefik
# Installs the Traefik Helm chart into the traefik namespace.
```

### Option 2: Automatically Create Namespace

```bash
helm install traefik traefik/traefik \
  --namespace traefik \
  --create-namespace
# Installs Traefik and creates the namespace if it does not exist.
```

### Option 3: Install or Upgrade

```bash
helm upgrade --install traefik traefik/traefik \
  --namespace traefik \
  --create-namespace \
  --wait
# Installs Traefik if the release does not exist.
# Upgrades Traefik if the release already exists.
# Creates the namespace if necessary.
# Waits for supported resources to become ready, subject to timeout.
```

## 3. Understanding the Three Traefik Names

Consider:

```bash
helm install traefik traefik/traefik -n traefik
```

There are three occurrences of `traefik`:

1. **First `traefik`: Release name**
   - The name assigned to the Helm installation.
   - Used to identify and manage the installed release.

2. **Second `traefik`: Repository alias**
   - The local repository name added using `helm repo add`.

3. **Third `traefik`: Chart name**
   - The actual Helm chart inside the repository.
   - Contains the templates and default values used to install Traefik.

The final `-n traefik` specifies the Kubernetes namespace.

## 4. Check Helm Releases and Installation Status

```bash
helm list
# Lists Helm releases in the current namespace.

helm list -A
# Lists Helm releases across all namespaces.

helm list -n traefik
# Lists Helm releases in the traefik namespace.

helm status traefik -n traefik
# Displays details and recorded status of the Traefik release.

helm get values traefik -n traefik
# Displays user-supplied values for the release.

helm get values traefik -n traefik --all
# Displays computed values, including chart defaults.

helm get manifest traefik -n traefik
# Displays the Kubernetes manifests generated for the release.
```

**Note:** Helm release status and Kubernetes workload health are different. Check the actual Pods and Services to verify that Traefik is running correctly.

## 5. Upgrade vs. Update

```bash
helm repo update
# Refreshes local Helm repository metadata.

helm upgrade traefik traefik/traefik -n traefik
# Upgrades an existing Traefik release using the chart.
```

| `helm repo update` | `helm upgrade` |
|---|---|
| Refreshes repository metadata. | Upgrades an installed release. |
| Does not modify running applications. | Can modify Kubernetes resources. |
| Helps discover newer chart versions. | Applies chart changes to the cluster. |
| Does not install Traefik. | Updates an existing installation. |

## 6. Uninstall Traefik and Remove Repository

```bash
helm uninstall traefik -n traefik
# Uninstalls the Traefik Helm release.

kubectl delete namespace traefik
# Deletes the traefik namespace and its namespaced resources.

helm repo remove traefik
# Removes the traefik repository alias from local Helm configuration.

helm repo list
# Verifies the configured repository list.
```

**Important:**
- `helm uninstall` removes resources managed by the release, subject to retention policies.
- It does not automatically delete the namespace.
- `kubectl delete namespace` deletes namespaced resources.
- `helm repo remove` removes the local repository configuration; it does not uninstall Traefik from Kubernetes.

## 7. Inspect IngressClass

```bash
kubectl get ingressclass
# Lists all IngressClasses in the cluster.

kubectl describe ingressclass <class-name>
# Displays detailed information about a specific IngressClass.

kubectl get ingressclass <class-name> -o yaml
# Displays the IngressClass configuration.
```

## 8. Inspect Ingress Resources

```bash
kubectl get ingress
# Lists Ingress resources in the current namespace.

kubectl get ingress -A
# Lists Ingress resources across all namespaces.

kubectl get ingress -o wide
# Displays Ingress resources with additional information.

kubectl get ingress <ingress-name>
# Displays a specific Ingress resource.

kubectl describe ingress <ingress-name>
# Displays detailed information, routing rules, backend Services, and events.

kubectl describe ingress <ingress-name> -n <namespace>
# Inspects an Ingress in the specified namespace.

kubectl get ingress <ingress-name> -o yaml
# Displays the complete Ingress configuration in YAML format.
```

## 9. Inspect Traefik Resources

```bash
kubectl get pods -n traefik
# Lists Traefik Pods.

kubectl get deployments -n traefik
# Lists Traefik Deployments.

kubectl get services -n traefik
# Lists Traefik Services.

kubectl describe service traefik -n traefik
# Displays Traefik Service details, ports, and endpoints.

kubectl logs -n traefik deployment/traefik
# Displays Traefik controller logs, if the Deployment is named traefik.

kubectl get endpointslices -n traefik
# Lists EndpointSlices in the traefik namespace.
```

## 10. Port Forwarding to the Ingress Controller

```bash
kubectl port-forward -n traefik svc/traefik 8080:80
# Forwards local port 8080 to port 80 of the Traefik Service.
```

Keep this command running while testing the application.

## 11. Test Host-Based and Path-Based Routing

### Using curl with a Host Header

```bash
curl -i -H "Host: shop.local" http://localhost:8080
# Sends a request with shop.local as the HTTP Host header.
# -i includes response headers in the output.
# -H sets a custom HTTP request header.
```

### Using a Specific Path

```bash
curl -i -H "Host: shop.local" http://localhost:8080/api
# Tests the /api path for the shop.local hostname.
```

### Using /etc/hosts

Add the following entry to your local `/etc/hosts` file:

```text
127.0.0.1 shop.local
```

Then access:

```bash
curl -i http://shop.local:8080
```

Or open the following URL in your browser:

```text
http://shop.local:8080
```

The hosts file resolves `shop.local` to localhost, while the Host header allows Traefik to match the configured hostname-based routing rule.

## 12. Useful Troubleshooting Workflow

```bash
# 1. Check whether the IngressClass exists.
kubectl get ingressclass

# 2. Check whether the Ingress resource exists.
kubectl get ingress -A

# 3. Inspect the Ingress rules.
kubectl describe ingress <ingress-name> -n <namespace>

# 4. Check whether Traefik Pods are running.
kubectl get pods -n traefik

# 5. Check the Traefik Service.
kubectl get svc -n traefik

# 6. Check the application Service.
kubectl get svc -n <application-namespace>

# 7. Check the application EndpointSlices.
kubectl get endpointslices -n <application-namespace>

# 8. Inspect Traefik logs.
kubectl logs -n traefik deployment/traefik

# 9. Test hostname-based routing.
curl -i -H "Host: shop.local" http://localhost:8080

# 10. Test path-based routing.
curl -i -H "Host: shop.local" http://localhost:8080/api
```

## Important Reminders

- `helm repo add` adds a chart repository to your local Helm configuration.
- `helm repo update` refreshes repository metadata.
- `helm install` installs a chart and creates a release.
- `helm upgrade` upgrades an existing release.
- `helm uninstall` removes an installed release.
- An Ingress resource defines routing rules; an Ingress Controller implements them.
- `ingressClassName` identifies which Ingress Controller should handle an Ingress resource.
- The Ingress Controller's Service exposes the routing layer.
- The application Service provides a stable endpoint for application Pods.
- `/etc/hosts` resolves hostnames locally; it does not configure Ingress routing.
- The HTTP Host header is used for hostname-based routing.
