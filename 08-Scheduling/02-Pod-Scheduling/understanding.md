# Kubernetes Pod Scheduling

## 1. What Is Pod Affinity?

Pod Affinity is a Kubernetes scheduling mechanism that allows us to schedule a Pod close to other Pods based on their labels and topology.

It is useful when two applications need to run in the same node, availability zone, or another topology domain.

**Example use case:**

Suppose we have a Frontend application and a Redis application. If we want the Frontend Pod to run in the same availability zone as a Redis Pod, we can use Pod Affinity.

### Example: Pod Affinity

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: frontend
  labels:
    app: frontend

spec:
  affinity:
    podAffinity:

      # Mandatory rule: frontend must be placed
      # in the same zone as a Redis Pod
      requiredDuringSchedulingIgnoredDuringExecution:
        # list cause if we want the multiple rules 
        # You want Kubernetes to enforce two placement restrictions:
        #   Don't schedule this Pod on a node that already has a database Pod.
        #   Don't schedule this Pod in a topology domain that already has a cache Pod
        - labelSelector:
            matchExpressions:
              - key: app  # List of keys means all expressions must match (logical AND).
                operator: In
                values:
                  - redis

          # Consider Pods in the same zone
          topologyKey: topology.kubernetes.io/zone

  containers:
    - name: frontend
      image: nginx
```

### Line-by-Line Explanation

| YAML Field | Explanation |
|---|---|
| `affinity` | Defines scheduling affinity rules. |
| `podAffinity` | Applies scheduling rules based on the location of other Pods. |
| `requiredDuringSchedulingIgnoredDuringExecution` | Defines a mandatory scheduling condition. |
| `labelSelector` | Identifies the existing Pods to which the rule applies. |
| `matchExpressions` | Defines label-matching conditions. |
| `key: app` | Checks the `app` label of existing Pods. |
| `operator: In` | Matches Pods whose label value belongs to the specified list. |
| `values: redis` | Selects Pods having `app=redis`. |
| `topologyKey` | Defines the topology domain in which matching Pods must be located. |

### What Is topologyKey?

`topologyKey` determines the level at which Kubernetes applies the affinity rule.

Common examples:

| topologyKey | Meaning |
|---|---|
| `kubernetes.io/hostname` | Same worker node. |
| `topology.kubernetes.io/zone` | Same availability zone. |
| `topology.kubernetes.io/region` | Same region. |

For example:

- `kubernetes.io/hostname` means the Frontend Pod must be scheduled on the same node as a matching Redis Pod.
- `topology.kubernetes.io/zone` means the Frontend Pod must be scheduled in the same availability zone as a matching Redis Pod, but not necessarily on the same node.

**Important:** The example uses the same namespace by default because no `namespaces` or `namespaceSelector` is specified.

## 2. What Is Pod Anti-Affinity?

Pod Anti-Affinity is the opposite of Pod Affinity.

It allows us to prevent specific Pods from being scheduled together within the same topology domain.

It is commonly used to distribute application replicas across different worker nodes or availability zones.

**Example use case:**

Suppose we have three Redis replicas. We want to distribute them across different worker nodes instead of running all three replicas on the same node.

### Example: Pod Anti-Affinity

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis

spec:
  replicas: 3

  selector:
    matchLabels:
      app: redis

  template:
    metadata:
      labels:
        app: redis

    spec:
      affinity:
        podAntiAffinity:

          # Mandatory rule: Do not place Redis replicas
          # on the same worker node
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchExpressions:
                  - key: app
                    operator: In
                    values:
                      - redis

              # Separate Pods at individual node level
              topologyKey: kubernetes.io/hostname

      containers:
        - name: redis
          image: redis:7
          ports:
            - containerPort: 6379
```

### Line-by-Line Explanation

| YAML Field | Explanation |
|---|---|
| `podAntiAffinity` | Defines rules to avoid placing matching Pods together. |
| `requiredDuringSchedulingIgnoredDuringExecution` | Mandatory anti-affinity scheduling rule. |
| `labelSelector` | Identifies the Pods that should be avoided in the same topology domain. |
| `matchExpressions` | Defines the label-matching conditions. |
| `key: app` | Checks the `app` label. |
| `values: redis` | Matches Redis Pods. |
| `topologyKey: kubernetes.io/hostname` | Prevents matching Redis Pods from sharing the same node. |

**Important:** With three Redis replicas and required anti-affinity at the hostname level, three eligible worker nodes are needed. If only two eligible nodes are available, at least one replica will remain Pending.

## 3. What Are the Different Types of Pod Affinity and Anti-Affinity?

Both Pod Affinity and Pod Anti-Affinity support two scheduling types.

### 1. requiredDuringSchedulingIgnoredDuringExecution

- Mandatory scheduling condition.
- Kubernetes schedules the Pod only when the configured condition is satisfied.
- If no eligible topology domain matches, the Pod remains Pending.
- If existing Pods move or labels change after scheduling, Kubernetes does not automatically evict the already-running Pod because of this rule.

### 2. preferredDuringSchedulingIgnoredDuringExecution

- Preferred scheduling condition.
- Kubernetes tries to satisfy the configured condition.
- If the condition cannot be satisfied, Kubernetes can schedule the Pod elsewhere.
- A weight is used to indicate the preference.

Example:

```yaml
affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels:
              app: redis
          topologyKey: kubernetes.io/hostname
```

Here, Kubernetes prefers to schedule the Pod on a node that does not already contain a matching Redis Pod.

## 4. What Happens If Pod Affinity or Anti-Affinity Conditions Are Not Satisfied?

It depends on whether we use `required` or `preferred`.

| Type | If Condition Does Not Match |
|---|---|
| Required Pod Affinity | Pod remains Pending if no eligible topology domain satisfies the rule. |
| Preferred Pod Affinity | Kubernetes can schedule the Pod elsewhere. |
| Required Pod Anti-Affinity | Kubernetes cannot schedule the Pod in a topology domain containing matching Pods. If no eligible domain is available, Pod remains Pending. |
| Preferred Pod Anti-Affinity | Kubernetes tries to avoid matching Pods but can schedule elsewhere. |

## 5. Difference Between Pod Affinity and Pod Anti-Affinity

| Pod Affinity | Pod Anti-Affinity |
|---|---|
| Tries to schedule Pods together. | Tries to schedule Pods separately. |
| Used for application proximity. | Used for workload distribution and availability. |
| Can place Frontend close to Redis. | Can distribute Redis replicas across nodes. |
| Uses `podAffinity`. | Uses `podAntiAffinity`. |

## 6. Node Affinity vs Pod Affinity

| Node Affinity | Pod Affinity |
|---|---|
| Schedules Pods based on node labels. | Schedules Pods based on labels of other Pods. |
| Checks node characteristics. | Checks existing Pod placement. |
| Example: Schedule on production nodes. | Example: Schedule Frontend in the same zone as Redis. |
| Uses `nodeAffinity`. | Uses `podAffinity`. |

**Interview takeaway:**

- Node Affinity: Where should my Pod run based on node labels?
- Pod Affinity: Where should my Pod run relative to other Pods?
- Pod Anti-Affinity: Where should my Pod avoid running relative to other Pods?