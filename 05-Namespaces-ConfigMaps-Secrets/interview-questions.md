# Kubernetes Namespaces, ConfigMaps, and Secrets — Interview Questions and Answers

# Part 1: Namespaces

## 1. What Is a Namespace in Kubernetes?

A Namespace in Kubernetes is a logical way to divide and organize resources inside a single Kubernetes cluster.

It helps us separate resources based on:
- Environments (Dev, QA, Production).
- Teams.
- Projects.
- Application workloads.

**Interview answer:** A Namespace provides logical isolation and organization of Kubernetes resources within a single cluster.

## 2. What Are Namespace-Scoped Resources?

Namespace-scoped resources belong to a particular namespace.

Examples:

- Pod
- Deployment
- ReplicaSet
- Service
- ConfigMap
- Secret
- PersistentVolumeClaim (PVC)
- ServiceAccount
- Role
- RoleBinding
- Job
- CronJob
- StatefulSet
- DaemonSet
- Ingress
- NetworkPolicy
- HorizontalPodAutoscaler (HPA)
- Gateway
- HTTPRoute

## 3. What Are Cluster-Scoped Resources?

Cluster-scoped resources exist at the cluster level and are not associated with any namespace.

Examples:

- Node
- Namespace
- PersistentVolume (PV)
- StorageClass
- ClusterRole
- ClusterRoleBinding
- CustomResourceDefinition (CRD)
- PriorityClass
- RuntimeClass
- MutatingWebhookConfiguration
- ValidatingWebhookConfiguration
- APIService
- GatewayClass

## 4. How Do You Identify Whether a Resource Is Namespace-Scoped or Cluster-Scoped?

We can use the following commands:

```bash
kubectl api-resources --namespaced=true
# Lists namespace-scoped resources.

kubectl api-resources --namespaced=false
# Lists cluster-scoped resources.
```

## 5. Can Two Namespaces Have Resources with the Same Name?

Yes. Two namespaces can have resources with the same name because their resource identities are separated by namespace.

Example:

```text
dev namespace:
  Deployment: nginx

production namespace:
  Deployment: nginx
```

Both Deployments can exist independently.

---

# Part 2: ConfigMaps

## 6. What Is a ConfigMap in Kubernetes?

ConfigMap is a Kubernetes object used to store non-confidential configuration data in key-value pairs.

It helps separate application configuration from application code or container images.

**Use cases:**
- Storing environment variables.
- Storing application configuration.
- Storing non-sensitive database connection details.
- Storing configuration files.
- Passing configuration data to containers.

## 7. What Are the Different Ways of Creating ConfigMaps?

There are four common methods.

### 1. Using Literal Values

```bash
kubectl create configmap my-config \
  --from-literal=APP_ENV=dev \
  --from-literal=APP_PORT=8080
```

Creates a ConfigMap using individual key-value pairs.

### 2. Using a File

```bash
kubectl create configmap my-config \
  --from-file=config.properties
```

The filename becomes the key, and the complete file content becomes its value.

### 3. Using an Environment File

```bash
kubectl create configmap my-config \
  --from-env-file=app.env
```

Each variable in the environment file becomes a separate key-value pair.

### 4. Using a YAML Manifest

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-config
data:
  APP_ENV: dev
  APP_PORT: "8080"
```

Apply:

```bash
kubectl apply -f configmap.yaml
```

## 8. What Is the Difference Between --from-file and --from-env-file?

| `--from-file` | `--from-env-file` |
|---|---|
| Uses the filename as the key. | Uses each variable name as a separate key. |
| Entire file becomes one value. | Each variable becomes an individual value. |
| Useful for application configuration files. | Useful for environment variable files. |

Example file: `config.properties`

```properties
APP_ENV=dev
APP_PORT=8080
```

Using `--from-file`:

```bash
kubectl create configmap my-config \
  --from-file=config.properties
```

Result:

```yaml
data:
  config.properties: |
    APP_ENV=dev
    APP_PORT=8080
```

Using `--from-env-file`:

```bash
kubectl create configmap my-config \
  --from-env-file=config.properties
```

Result:

```yaml
data:
  APP_ENV: dev
  APP_PORT: "8080"
```

## 9. What Are the Different Ways of Consuming ConfigMaps Inside a Pod?

There are three common ways:

1. Using `env` – Imports an individual ConfigMap key as an environment variable.
2. Using `envFrom` – Imports all eligible ConfigMap entries as environment variables.
3. Using Volume Mount – Mounts ConfigMap data as files inside the container.

### Method 1: Using env

```yaml
env:
  - name: APP_ENV
    valueFrom:
      configMapKeyRef:
        name: my-config
        key: APP_ENV
```

Explanation:

- `env`: Defines environment variables for the container.
- `name`: Environment variable name inside the container.
- `valueFrom`: Specifies that the value comes from another Kubernetes resource.
- `configMapKeyRef`: References a specific ConfigMap key.
- `name`: Name of the ConfigMap.
- `key`: Key whose value should be imported.

### Method 2: Using envFrom

```yaml
envFrom:
  - configMapRef:
      name: my-config
```

This imports all eligible ConfigMap keys as environment variables.

### Method 3: Using Volume Mount

```yaml
spec:
  containers:
    - name: nginx
      image: nginx:1.28
      volumeMounts:
        - name: config-volume
          mountPath: /etc/config

  volumes:
    - name: config-volume
      configMap:
        name: my-config
```

The ConfigMap entries are mounted as files inside `/etc/config`.

Example:

```bash
cat /etc/config/APP_ENV
```

## 10. What Is the Difference Between env, envFrom, and Volume Mount?

| Feature | env | envFrom | Volume Mount |
|---|---|---|---|
| Purpose | Import a specific key. | Import all eligible keys. | Mount data as files. |
| Source | `configMapKeyRef` | `configMapRef` | `volumes.configMap` |
| Access | Environment variable. | Environment variable. | File inside container. |
| Selection | Individual key. | All eligible keys by default. | All keys by default. |
| Custom variable names | Yes. | Using `prefix`. | Not applicable. |
| ConfigMap updates | Not reflected automatically. | Not reflected automatically. | Reflected eventually. |
| Container restart | Required to get updated values. | Required to get updated values. | Not required for file projection updates. |
| Application reload | Restart/reload needed. | Restart/reload needed. | Depends on application. |

## 11. Where Does the ConfigMap Volume Get Mounted?

Kubernetes mounts ConfigMap volumes inside the container at the path specified by `mountPath`.

Example:

```yaml
volumeMounts:
  - name: config-volume
    mountPath: /etc/config

volumes:
  - name: config-volume
    configMap:
      name: my-config
```

The files become available under:

```text
/etc/config/
```

ConfigMap volumes are backed by memory-backed storage on the node, rather than being ordinary persistent disk volumes.

We can inspect the mounted filesystem using:

```bash
df -hT /etc/config
```

## 12. What Happens When We Update a ConfigMap After Pod Creation?

The behaviour depends on how the ConfigMap is consumed.

**Using env:**
- Environment variables are not updated automatically.
- Restarting the container or recreating the Pod is required.

**Using envFrom:**
- Same behaviour as `env`.
- Existing environment variables remain unchanged.

**Using Volume Mount:**
- Kubernetes eventually updates the projected files.
- The application must reload the configuration to use the new values.

Important: ConfigMap volume updates are not immediate, and updates through `subPath` mounts are not propagated automatically.

## 13. I Updated a ConfigMap, but My Application Is Still Using the Old Configuration. What Will You Do?

First, I will identify how the application consumes the ConfigMap.

- If it uses `env` or `envFrom`, I will restart the Deployment because existing container environment variables do not change automatically.
- If it uses a volume mount, I will verify whether the mounted files have been updated.
- If the files are updated but the application still uses old values, I will check whether the application supports dynamic configuration reload.
- If dynamic reload is not supported, I will restart the application.

Command:

```bash
kubectl rollout restart deployment my-deployment

kubectl rollout status deployment my-deployment
```

## 14. What Is an Immutable ConfigMap?

An Immutable ConfigMap is a ConfigMap whose data cannot be modified after creation.

Example:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-config
immutable: true
data:
  APP_ENV: production
```

Once `immutable: true` is set:
- Its data cannot be modified.
- The immutable setting cannot be changed back to false.
- To change its data, we must delete and recreate the ConfigMap.

---

# Part 3: Kubernetes Secrets

## 15. What Are Secrets in Kubernetes?

Kubernetes Secrets are objects used to store sensitive information such as:

- Database passwords.
- API tokens.
- SSH keys.
- TLS certificates.
- Registry credentials.

Instead of hardcoding sensitive information inside application code or container images, we store it in Kubernetes Secrets.

## 16. Are Kubernetes Secrets Encrypted?

By default, Kubernetes Secret data is Base64-encoded, not encrypted.

Important points:

- Base64 is an encoding mechanism, not encryption.
- Anyone with permission to read the Secret can decode it.
- Kubernetes supports encryption at rest using an EncryptionConfiguration.
- KMS providers can be integrated for encryption key management.

**Interview answer:** Kubernetes Secrets are Base64-encoded by default, not encrypted. We can enable encryption at rest to protect Secret data stored in etcd.

## 17. How Are Secrets Stored in etcd?

Kubernetes stores Secret objects in etcd, which is the cluster's key-value database.

By default:
- Secret data is stored in Base64-encoded form.
- If encryption at rest is enabled, Secret data is encrypted before being stored in etcd.
- RBAC controls which users and service accounts can access Secrets.

## 18. What Are the Different Types of Kubernetes Secrets?

| Secret Type | Purpose | Real-Time Usage |
|---|---|---|
| `Opaque` | Stores generic sensitive data. | Database username and password. |
| `kubernetes.io/dockerconfigjson` | Stores Docker registry credentials. | Pulling private Docker images. |
| `kubernetes.io/tls` | Stores TLS certificate and private key. | HTTPS configuration. |
| `kubernetes.io/basic-auth` | Stores username and password. | Basic authentication. |
| `kubernetes.io/ssh-auth` | Stores SSH private key. | Git repository authentication. |
| `kubernetes.io/service-account-token` | Stores ServiceAccount authentication tokens. | Legacy ServiceAccount authentication. |
| `kubernetes.io/dockercfg` | Stores legacy Docker registry credentials. | Older private registry configurations. |
| `bootstrap.kubernetes.io/token` | Stores bootstrap tokens. | Joining worker nodes to a cluster. |

## 19. What Is Encryption at Rest in Kubernetes?

Encryption at Rest means encrypting sensitive data before storing it in the database (etcd), so that the original data cannot be read directly from the underlying storage without the required decryption mechanism.

It helps protect sensitive information if someone gains access to the underlying etcd storage.

## 20. What Are the Different Ways of Creating Kubernetes Secrets?

There are four common methods.

### 1. Using Literal Values

```bash
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=admin123
```

### 2. Using Files

```bash
kubectl create secret generic tls-secret \
  --from-file=server.crt \
  --from-file=server.key
```

### 3. Using stringData in YAML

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

`stringData` accepts plain-text values and Kubernetes converts them into the Secret's encoded `data` representation when storing the object.

### 4. Using data in YAML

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

## 21. What Are the Different Ways of Consuming Secrets Inside a Pod?

There are three common methods:

1. `secretKeyRef` – Imports a specific Secret key as an environment variable.
2. `envFrom` – Imports all eligible Secret keys as environment variables.
3. Volume Mount – Mounts Secret data as files inside the container.

### Method 1: Using secretKeyRef

```yaml
env:
  - name: DB_USERNAME
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: username
```

This imports a specific Secret key as an environment variable.

### Method 2: Using envFrom

```yaml
envFrom:
  - secretRef:
      name: db-secret
```

This imports all eligible Secret keys as environment variables.

### Method 3: Using Volume Mount

```yaml
volumeMounts:
  - name: secret-volume
    mountPath: /etc/secrets
    readOnly: true

volumes:
  - name: secret-volume
    secret:
      secretName: db-secret
```

This mounts Secret data as files inside the container.

Example:

```bash
cat /etc/secrets/username
```

## 22. What Happens to a Pod When We Update a Secret?

The behaviour depends on how the Secret is consumed.

**Using env or envFrom:**
- Existing environment variables are not updated automatically.
- A container restart or Pod recreation is required.

**Using Volume Mount:**
- Kubernetes eventually updates the mounted files.
- The application must reload the updated files to use the new values.
- If dynamic reload is not supported, restart the application.

## 23. What Is an Immutable Secret in Kubernetes?

An Immutable Secret is a Secret whose data cannot be modified after creation.

Example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
immutable: true
data:
  username: YWRtaW4=
```

Once `immutable: true` is set:
- Secret data cannot be modified.
- The immutable setting cannot be changed back to false.
- To update the data, we must delete and recreate the Secret.

## 24. How Do We Secure Kubernetes Secrets?

These are common methods used in production environments.

| Method | How It Secures Secrets | Real-Time Usage |
|---|---|---|
| Encryption at Rest | Encrypts Secret data before storing it in etcd. | Protects data stored in etcd. |
| RBAC | Restricts who can access Secrets. | Only authorized users and service accounts. |
| Namespaces | Separates resources between environments. | Dev, QA, and Production. |
| KMS | Manages encryption keys securely. | AWS KMS, Azure Key Vault. |
| HashiCorp Vault | Stores and manages sensitive credentials externally. | Database passwords and API tokens. |
| External Secrets Operator | Fetches secrets from external providers into Kubernetes. | AWS Secrets Manager and Vault. |
| Immutable Secrets | Prevents accidental modification. | Production credentials. |

**Interview answer:** We secure Kubernetes Secrets using encryption at rest, RBAC, restricted ServiceAccount permissions, external secret managers, and appropriate namespace isolation.

## 25. How Do We Push Kubernetes Secrets to GitHub Securely?

Never push plain Kubernetes Secret YAML files containing actual credentials to GitHub.

Common approaches:

| Method | How It Works | Usage |
|---|---|---|
| `.gitignore` | Prevents local Secret files from being committed. | Excluding sensitive YAML files. |
| CI/CD Environment Variables | Stores credentials securely in pipeline settings. | GitHub Actions Secrets. |
| Sealed Secrets | Encrypts Kubernetes Secrets so encrypted YAML can be committed to Git. | GitOps workflows. |
| HashiCorp Vault | Stores secrets outside GitHub and Kubernetes manifests. | Production environments. |
| External Secrets Operator | Fetches secrets from AWS Secrets Manager, Vault, etc. | Automated secret synchronization. |
| SOPS | Encrypts sensitive YAML files before committing them. | GitOps with Argo CD or Flux. |

**Interview answer:** We should never commit plaintext credentials to GitHub. We can use GitHub Actions Secrets, Sealed Secrets, SOPS, HashiCorp Vault, or External Secrets Operator to manage credentials securely.

---

# Part 4: ConfigMap vs Secret

## 26. What Is the Difference Between ConfigMap and Secret?

| ConfigMap | Secret |
|---|---|
| Stores non-sensitive data. | Stores sensitive data. |
| Usually stores plain-text configuration. | Base64-encoded by default. |
| Used for application configuration. | Used for passwords, tokens, and certificates. |
| Can be consumed through env, envFrom, and volume mounts. | Can be consumed through env, envFrom, and volume mounts. |
| Not designed for confidential information. | Designed for sensitive information. |
| Encryption at rest is not normally required for its data. | Encryption at rest is recommended. |

**Interview answer:** ConfigMaps store non-sensitive application configuration, whereas Secrets store sensitive information such as passwords, API tokens, and certificates. Both can be injected into containers through environment variables or mounted as files.

## 27. What Is the Difference Between Environment Variables and Volume Mounts for ConfigMaps and Secrets?

| Environment Variables | Volume Mounts |
|---|---|
| Values are injected when the container starts. | Values are projected as files inside the container. |
| Existing values do not update automatically. | Files are updated eventually. |
| Container restart is required to receive updated environment values. | Application reload may be sufficient. |
| Suitable for application startup configuration. | Suitable for configuration files and certificates. |

readOnly: true → Controls whether the container can modify the mounted files.
immutable: true → Prevents changes to the Kubernetes Secret object itself.