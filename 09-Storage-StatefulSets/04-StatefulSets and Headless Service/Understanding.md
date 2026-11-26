# StatefulSets and Headless Services – Understanding

## 1. What is a Headless Service?

A Headless Service is a Kubernetes Service that does not receive a ClusterIP.

Instead of providing one common virtual IP for accessing a group of Pods, it allows clients to discover individual Pods through DNS.

### headless-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
  namespace: database
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
    - name: postgres
      port: 5432
      targetPort: 5432
```

### Important Fields

| YAML Field | Explanation |
|---|---|
| apiVersion | Kubernetes API version. |
| kind | Defines the resource as Service. |
| metadata.name | Headless Service name. |
| metadata.namespace | Namespace where Service is created. |
| clusterIP: None | Makes the Service headless. |
| selector | Identifies the matching Pods. |
| ports | Defines the Service port. |
| targetPort | Port exposed by the application container. |

---

## 2. What Happens Internally?

1. The Service selector identifies Pods with `app: postgres`.
2. Kubernetes tracks matching Pods through EndpointSlices.
3. CoreDNS watches Kubernetes Service and EndpointSlice information.
4. CoreDNS provides DNS records for the Service and individual StatefulSet Pods.
5. A client queries DNS and receives the corresponding Pod IP address or addresses.

### DNS Resolution

Assume:

- StatefulSet: `postgres`
- Headless Service: `postgres-headless`
- Namespace: `database`
- Replicas: 3

| DNS Name | Resolves To |
|---|---|
| postgres-headless.database.svc.cluster.local | Pod endpoint IPs for the Service |
| postgres-0.postgres-headless.database.svc.cluster.local | IP of postgres-0 |
| postgres-1.postgres-headless.database.svc.cluster.local | IP of postgres-1 |
| postgres-2.postgres-headless.database.svc.cluster.local | IP of postgres-2 |

**Important:** The individual Pod DNS names are available because the StatefulSet uses the Headless Service as its governing Service.

Individual Pod records are normally published for ready endpoints. The `publishNotReadyAddresses: true` option can change this behaviour.

---

## 3. Complete StatefulSet YAML

**File: statefulset.yaml**

This example creates:
- One Headless Service.
- One StatefulSet.
- Three PostgreSQL Pods.
- Three individual PVCs through `volumeClaimTemplates`.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
  namespace: database
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
    - name: postgres
      port: 5432
      targetPort: 5432

---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: database
  labels:
    app: postgres

spec:
  serviceName: postgres-headless
  replicas: 3

  podManagementPolicy: OrderedReady

  selector:
    matchLabels:
      app: postgres

  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:16
          ports:
            - name: postgres
              containerPort: 5432

          env:
            - name: POSTGRES_PASSWORD
              value: example-password

          volumeMounts:
            - name: postgres-data
              mountPath: /var/lib/postgresql/data

  volumeClaimTemplates:
    - metadata:
        name: postgres-data
      spec:
        accessModes:
          - ReadWriteOnce
        storageClassName: standard
        resources:
          requests:
            storage: 2Gi
```

**Important:** The `standard` StorageClass must already exist in your cluster. For production, store database credentials in Kubernetes Secrets rather than hardcoding passwords in the manifest.

---

## 4. Mandatory vs Optional StatefulSet Fields

### At the StatefulSet Resource Level

| Field | Mandatory? | Purpose |
|---|---|---|
| apiVersion | Yes | API version (apps/v1). |
| kind | Yes | Must be StatefulSet. |
| metadata | Yes | Resource metadata. |
| metadata.name | Yes | StatefulSet name. |
| spec | Yes | Desired configuration. |
| spec.serviceName | Yes | Governing Service name. |
| spec.selector | Yes | Selects managed Pods. |
| spec.template | Yes | Pod definition. |
| spec.replicas | Optional | Defaults to 1. |
| spec.volumeClaimTemplates | Optional | Creates per-Pod PVCs. |
| spec.podManagementPolicy | Optional | Defaults to OrderedReady. |
| spec.updateStrategy | Optional | Defaults to RollingUpdate. |
| spec.revisionHistoryLimit | Optional | Defaults to 10. |
| spec.minReadySeconds | Optional | Defaults to 0. |
| spec.persistentVolumeClaimRetentionPolicy | Optional | Controls PVC retention/deletion. |
| spec.ordinals | Optional | Controls starting Pod ordinal. |

---

## 5. spec.podManagementPolicy

Controls how StatefulSet Pods are created and deleted.

| Option | Behaviour |
|---|---|
| OrderedReady | Creates Pods sequentially and waits for each to become Ready before proceeding. |
| Parallel | Creates or deletes Pods without waiting for the others. |

### OrderedReady

For three replicas:

```text
postgres-0 → Ready
      |
      v
postgres-1 → Ready
      |
      v
postgres-2 → Ready
```

The default behaviour is OrderedReady.

### Parallel

All replicas can be created or deleted without waiting for the other Pods to become Ready or terminate.

---

## 6. Understanding volumeClaimTemplates

```yaml
volumeClaimTemplates:
  - metadata:
      name: postgres-data
    spec:
      accessModes:
        - ReadWriteOnce
      storageClassName: standard
      resources:
        requests:
          storage: 2Gi
```

### Available Fields

| Field | Purpose |
|---|---|
| metadata.name | Name used by the Pod's volumeMount. |
| accessModes | RWO, ROX, RWX, RWOP, subject to driver support. |
| storageClassName | Selects the StorageClass. |
| resources.requests.storage | Requested storage capacity. |
| volumeMode | Filesystem or Block. |
| selector | Selects matching static PVs. |
| dataSource | Uses an existing snapshot or PVC as a source, where supported. |

### How Are PVC Names Generated?

Kubernetes generates the PVC name by combining:

```text
<volumeClaimTemplate-name>-<statefulset-pod-name>
```

For example:

```text
postgres-data-postgres-0
postgres-data-postgres-1
postgres-data-postgres-2
```

### Why Does postgres-data Appear in Two Places?

In the StatefulSet YAML:

```yaml
volumeClaimTemplates:
  - metadata:
      name: postgres-data
```

And:

```yaml
template:
  spec:
    containers:
      - name: postgres
        volumeMounts:
          - name: postgres-data
            mountPath: /var/lib/postgresql/data
```

Explanation:

- `volumeClaimTemplates.metadata.name`: Defines the PVC template name.
- `volumeMounts.name`: References the volume created from that claim template.
- `mountPath`: Defines where the volume is mounted inside the container.

Both names must match.

---

## 7. persistentVolumeClaimRetentionPolicy

Controls what happens to PVCs when a StatefulSet is deleted or scaled down.

Example:

```yaml
persistentVolumeClaimRetentionPolicy:
  whenDeleted: Retain
  whenScaled: Retain
```

### Available Options

| Option | Meaning |
|---|---|
| Retain | Keep the PVC. |
| Delete | Delete the PVC. |

### whenDeleted

Defines what happens to PVCs when the StatefulSet is deleted.

### whenScaled

Defines what happens to PVCs when the StatefulSet is scaled down and Pods are removed.

**Default behaviour:** PVCs are retained for both scenarios when no retention policy is configured.

**Important:** PVC deletion does not always mean underlying storage deletion. The PV reclaim policy also determines what happens to the underlying storage.

---

## 8. Can We Have Multiple volumeClaimTemplates?

Yes. You can define multiple volume claim templates in a single StatefulSet.

For example, suppose a database application needs:

- One volume for database data.
- Another volume for database logs.
- Another volume for database backups.

Example:

```yaml
volumeClaimTemplates:
  - metadata:
      name: database-data
    spec:
      accessModes:
        - ReadWriteOnce
      resources:
        requests:
          storage: 10Gi

  - metadata:
      name: database-logs
    spec:
      accessModes:
        - ReadWriteOnce
      resources:
        requests:
          storage: 5Gi
```

Each Pod gets a separate PVC for each template.

---

## 9. StatefulSet Configuration Immutability

StatefulSet specifications have immutability restrictions.

In particular, `volumeClaimTemplates` cannot normally be modified through an ordinary StatefulSet update.

If you need to change storage configuration, plan an appropriate migration or replacement strategy rather than assuming that editing the template will resize existing PVCs.

For supported volume expansion, update the existing PVC request directly when the StorageClass and CSI driver support expansion.

---

## 10. StatefulSet vs Headless Service Relationship

```text
StatefulSet
    |
    | serviceName: postgres-headless
    |
    v
Headless Service
    |
    | selector: app=postgres
    |
    v
EndpointSlices
    |
    v
CoreDNS
    |
    +---- postgres-0.postgres-headless.database.svc.cluster.local
    |
    +---- postgres-1.postgres-headless.database.svc.cluster.local
    |
    +---- postgres-2.postgres-headless.database.svc.cluster.local
```

The Headless Service provides stable network discovery for individual StatefulSet Pods.

The StatefulSet provides stable Pod identities and manages the lifecycle of those Pods.

They work together, but they are separate Kubernetes resources.