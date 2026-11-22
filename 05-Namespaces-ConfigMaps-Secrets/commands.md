# Kubernetes Namespaces, ConfigMaps, and Secrets — Commands

## 1. Namespace Commands

```bash
kubectl get namespaces
# Lists all namespaces in the cluster.

kubectl get ns
# Short form for listing namespaces.

kubectl create namespace dev
# Creates a namespace named dev.

kubectl describe namespace dev
# Displays detailed information about the namespace.

kubectl delete namespace dev
# Deletes the namespace and its namespaced resources.

kubectl get namespaces -w
# Watches namespace changes continuously.
```

### Identify Resource Scope

```bash
kubectl api-resources --namespaced=true
# Lists namespace-scoped Kubernetes resources.

kubectl api-resources --namespaced=false
# Lists cluster-scoped Kubernetes resources.

kubectl api-resources
# Lists all available API resources.
```

### Namespace YAML Manifest

**namespace.yaml**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
```

Apply the manifest:

```bash
kubectl apply -f namespace.yaml
```

### Create Resources Inside a Namespace

```bash
kubectl apply -f deployment.yaml -n dev
# Creates or updates the resource in the dev namespace.

kubectl get pods -n dev
# Lists Pods in the dev namespace.

kubectl get all -n dev
# Lists common resources in the dev namespace.
```

**Important:** For namespaced resources, use `metadata.namespace` in the resource manifest to specify the namespace.

Example:

```yaml
metadata:
  name: nginx
  namespace: dev
```

A Namespace resource itself does not need a `metadata.namespace` field.

---

## 2. ConfigMap Commands

### List ConfigMaps

```bash
kubectl get configmaps
# Lists ConfigMaps in the current namespace.

kubectl get cm
# Short form for listing ConfigMaps.

kubectl get cm my-config
# Gets a specific ConfigMap.

kubectl get cm -A
# Lists ConfigMaps across all namespaces.

kubectl get cm -n dev
# Lists ConfigMaps in the dev namespace.
```

### Inspect ConfigMaps

```bash
kubectl describe cm my-config
# Displays detailed information about a ConfigMap.

kubectl get cm my-config -o yaml
# Displays the ConfigMap in YAML format.

kubectl get cm my-config -o json
# Displays the ConfigMap in JSON format.
```

### Create ConfigMaps

**1. Using Literal Values**

```bash
kubectl create configmap my-config \
  --from-literal=APP_ENV=dev \
  --from-literal=APP_PORT=8080
# Creates a ConfigMap using individual key-value pairs.
```

**2. Using a File**

```bash
kubectl create configmap my-config \
  --from-file=config.properties
# Creates a ConfigMap where the filename becomes the key
# and the file contents become its value.
```

**3. Using a Directory**

```bash
kubectl create configmap my-config \
  --from-file=./config/
# Creates multiple ConfigMap entries from eligible files
# inside the specified directory.
```

**4. Using an Environment File**

```bash
kubectl create configmap my-config \
  --from-env-file=app.env
# Creates a ConfigMap using each environment variable
# in the file as a separate key-value pair.
```

**5. Using a YAML Manifest**

```bash
kubectl apply -f configmap.yaml
# Creates or updates a ConfigMap using YAML.
```

### ConfigMap YAML Example

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-config
data:
  APP_ENV: dev
  APP_PORT: "8080"
```

### Update ConfigMaps

```bash
kubectl edit cm my-config
# Opens the ConfigMap for direct editing.

kubectl apply -f configmap.yaml
# Applies changes from the YAML manifest.
```

### Delete ConfigMaps

```bash
kubectl delete cm my-config
# Deletes a specific ConfigMap.

kubectl delete -f configmap.yaml
# Deletes the ConfigMap defined in the YAML file.

kubectl delete cm config1 config2
# Deletes multiple ConfigMaps.

kubectl delete cm --all
# Deletes all ConfigMaps in the current namespace.
```

---

## 3. Secret Commands

### List Secrets

```bash
kubectl get secrets
# Lists Secrets in the current namespace.

kubectl get secret my-secret
# Gets a specific Secret.

kubectl get secrets -A
# Lists Secrets across all namespaces.

kubectl get secrets -n dev
# Lists Secrets in the dev namespace.
```

### Inspect Secrets

```bash
kubectl describe secret my-secret
# Displays Secret metadata and key names.
# It does not display the actual Secret values.

kubectl get secret my-secret -o yaml
# Displays the Secret in YAML format.

kubectl get secret my-secret -o json
# Displays the Secret in JSON format.
```

### Create Secrets

**1. Using Literal Values**

```bash
kubectl create secret generic my-secret \
  --from-literal=username=admin \
  --from-literal=password=admin123
# Creates a generic Secret using literal key-value pairs.
```

**2. Using Files**

```bash
kubectl create secret generic tls-secret \
  --from-file=server.crt \
  --from-file=server.key
# Creates a Secret using file contents.
```

**3. Using YAML with stringData**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:
  username: admin
  password: admin123
```

Apply:

```bash
kubectl apply -f secret.yaml
```

**4. Using YAML with data**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  username: YWRtaW4=
  password: YWRtaW4xMjM=
```

The values under `data` must be Base64-encoded.

### Decode a Secret Value

```bash
kubectl get secret my-secret \
  -o jsonpath='{.data.password}' | base64 --decode
# Decodes the password stored in the Secret.
```

**Important:** Base64 decoding does not decrypt a Secret. It only converts the encoded value back into its original representation.

### Update Secrets

```bash
kubectl edit secret my-secret
# Opens the Secret for editing.

kubectl apply -f secret.yaml
# Applies changes from the Secret YAML manifest.
```

### Delete Secrets

```bash
kubectl delete secret my-secret
# Deletes a specific Secret.

kubectl delete -f secret.yaml
# Deletes the Secret defined in the YAML file.

kubectl delete secret secret1 secret2
# Deletes multiple Secrets.

kubectl delete secrets --all
# Deletes all Secrets in the current namespace.
```

---

## 4. Verify ConfigMaps and Secrets Inside a Pod

### Check Environment Variables

```bash
kubectl exec -it my-pod -- printenv
# Displays all environment variables.

kubectl exec -it my-pod -- printenv APP_ENV
# Displays a specific environment variable.

kubectl exec -it my-pod -- sh
# Opens a shell inside the container, if available.
```

### Check Mounted ConfigMap Files

```bash
kubectl exec -it my-pod -- ls /etc/config
# Lists files mounted from the ConfigMap.

kubectl exec -it my-pod -- cat /etc/config/APP_ENV
# Reads a specific ConfigMap-mounted file.
```

### Check Mounted Secret Files

```bash
kubectl exec -it my-pod -- ls /etc/secrets
# Lists files mounted from the Secret.

kubectl exec -it my-pod -- cat /etc/secrets/username
# Reads a specific mounted Secret file.
```

Avoid displaying actual credentials in shared terminals, logs, or screenshots.

---

## 5. Restart Deployment After ConfigMap or Secret Updates

When ConfigMaps or Secrets are consumed through environment variables, existing container environment variables do not update automatically.

Restart the Deployment to recreate its Pods:

```bash
kubectl rollout restart deployment my-deployment
# Restarts Pods managed by the Deployment.

kubectl rollout status deployment my-deployment
# Checks whether the rollout completed successfully.

kubectl get pods
# Checks the newly created Pods.
```

**Important:** Volume-mounted ConfigMaps and Secrets are updated eventually by Kubernetes, but the application must reload the updated files to use the new configuration. Restarting is not always necessary for volume-based consumption.

---

## 6. Useful Troubleshooting Commands

```bash
# Check namespaces.
kubectl get ns

# Check ConfigMaps.
kubectl get cm -A

# Inspect a ConfigMap.
kubectl describe cm my-config

# Check Secrets.
kubectl get secrets -A

# Inspect Secret metadata.
kubectl describe secret my-secret

# Check Pod environment variables.
kubectl exec -it my-pod -- printenv

# Check mounted configuration files.
kubectl exec -it my-pod -- ls /etc/config

# Check mounted Secret files.
kubectl exec -it my-pod -- ls /etc/secrets

# Restart the application.
kubectl rollout restart deployment my-deployment

# Verify rollout.
kubectl rollout status deployment my-deployment
```

## Important Reminders

- Namespace separates and organizes Kubernetes resources.
- ConfigMap stores non-sensitive application configuration.
- Secret stores sensitive information.
- `env` imports individual keys.
- `envFrom` imports all eligible keys as environment variables.
- Volume mounts expose ConfigMap or Secret data as files.
- Environment variables are not updated automatically in existing containers.
- Mounted ConfigMap and Secret files are updated eventually.
- Base64 is encoding, not encryption.
- Kubernetes Secrets should be protected using RBAC and encryption at rest.
