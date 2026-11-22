# Kubernetes Taints, Tolerations and Priority

# Part 1: Taints and Tolerations

## 1. What Are Taints in Kubernetes?

Taints are applied to Kubernetes nodes to prevent Pods from being scheduled on them unless those Pods have matching tolerations.

They help control which workloads are allowed to run on specific nodes.

**Example use cases:**
- Reserve specific nodes for production workloads.
- Prevent normal workloads from running on GPU nodes.
- Prevent Pods from running on unhealthy nodes.
- Dedicate nodes to specific teams or applications.

### Taint Syntax

```bash
kubectl taint nodes <node-name> key=value:effect
```

Example:

```bash
kubectl taint nodes worker-1 environment=production:NoSchedule
```

Here:
- `worker-1` is the node receiving the taint.
- `environment` is the taint key.
- `production` is the taint value.
- `NoSchedule` is the effect.

Now, Kubernetes will not schedule new Pods on this node unless they have a matching toleration.

## 2. What Are the Different Taint Effects?

There are three main taint effects:

| Effect | Meaning |
|---|---|
| `NoSchedule` | Prevents new Pods from being scheduled unless they tolerate the taint. Existing Pods continue running. |
| `PreferNoSchedule` | Kubernetes tries to avoid scheduling Pods on the node but can schedule them if necessary. |
| `NoExecute` | Prevents new non-tolerating Pods from being scheduled and evicts existing non-tolerating Pods. |

### Example

```bash
# Apply NoSchedule taint
kubectl taint nodes worker-1 environment=production:NoSchedule

# Apply PreferNoSchedule taint
kubectl taint nodes worker-1 environment=production:PreferNoSchedule

# Apply NoExecute taint
kubectl taint nodes worker-1 environment=production:NoExecute
```

## 3. What Are Tolerations?

Tolerations are configured inside the Pod specification.

They allow a Pod to be scheduled on a node that has a matching taint.

**Important:** A toleration does not guarantee that a Pod will be scheduled on that node. It only removes the taint as a scheduling restriction. Other scheduling rules still apply.

### Example: Taint and Toleration

First, apply a taint to a worker node:

```bash
kubectl taint nodes worker-1 environment=production:NoSchedule
```

Now, create a Pod with a matching toleration:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx

spec:
  tolerations:
    - key: environment
      operator: Equal
      value: production
      effect: NoSchedule

  containers:
    - name: nginx
      image: nginx
```

Now the Pod is allowed to run on `worker-1`, assuming all other scheduling requirements are satisfied.

## 4. Line-by-Line Explanation of Tolerations

| YAML Field | Explanation |
|---|---|
| `tolerations` | Defines which node taints the Pod can tolerate. |
| `key` | Specifies the taint key to match. |
| `operator` | Specifies how the toleration matches the taint. |
| `value` | Specifies the taint value to match. |
| `effect` | Specifies the taint effect to tolerate. |

### Different Toleration Operators

| Operator | Meaning |
|---|---|
| `Equal` | Taint key and value must match the toleration. |
| `Exists` | Only the taint key needs to match; the value is ignored. |

Example using `Exists`:

```yaml
tolerations:
  - key: environment
    operator: Exists
    effect: NoSchedule
```

This tolerates `NoSchedule` taints with the key `environment`, regardless of their values.

## 5. What Is tolerationSeconds?

`tolerationSeconds` specifies how long a Pod can remain on a node after a matching `NoExecute` taint is applied.

Example:

```yaml
tolerations:
  - key: environment
    operator: Equal
    value: production
    effect: NoExecute
    tolerationSeconds: 60
```

Here:
- The Pod tolerates the matching `NoExecute` taint.
- If that taint is applied, the Pod can remain on the node for up to 60 seconds.
- After that period, Kubernetes can evict the Pod if the taint remains.

**Important:** `tolerationSeconds` applies to `NoExecute`, not `NoSchedule` or `PreferNoSchedule`.

If `tolerationSeconds` is omitted for a matching `NoExecute` toleration, the Pod can tolerate the taint indefinitely.

## 6. Common Kubernetes Automatic Taints

Kubernetes automatically applies certain taints to nodes when node health or resource-related issues occur.

| Taint Key | Meaning | Common Effect |
|---|---|---|
| `node.kubernetes.io/not-ready` | Node is not ready (`Ready=False`). | NoExecute |
| `node.kubernetes.io/unreachable` | Control plane cannot communicate with the node (`Ready=Unknown`). | NoExecute |
| `node.kubernetes.io/memory-pressure` | Node has low available memory. | NoSchedule |
| `node.kubernetes.io/disk-pressure` | Node has disk space or inode pressure. | NoSchedule |
| `node.kubernetes.io/pid-pressure` | Node has too many processes. | NoSchedule |
| `node.kubernetes.io/network-unavailable` | Node network is unavailable. | NoSchedule |
| `node.kubernetes.io/unschedulable` | Node has been marked unschedulable. | NoSchedule |

**Important:** These are common effects, not immutable defaults for every cluster configuration. Kubernetes also has built-in tolerations for some node-health taints, and their behavior depends on the Pod configuration and cluster components.

## 7. Common Taint and Toleration Commands

```bash
# List nodes
kubectl get nodes

# Check node taints and other details
kubectl describe node <node-name>

# Apply a taint
kubectl taint nodes <node-name> environment=production:NoSchedule

# Remove a specific taint
kubectl taint nodes <node-name> environment=production:NoSchedule-

# Check all node taints
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints
```

## 8. Difference Between Taints and Tolerations

| Taints | Tolerations |
|---|---|
| Applied to nodes. | Configured in Pod specifications. |
| Repel Pods that do not tolerate them. | Allow Pods to tolerate matching taints. |
| Control which workloads can run on a node. | Allow specific workloads onto tainted nodes. |
| Defined using key, value and effect. | Defined using key, operator, value and effect. |

**Easy way to remember:**

- Taint = Node says, "Do not schedule Pods here unless they are allowed."
- Toleration = Pod says, "I am allowed to run on a node with this taint."

---

# Part 2: Priority and PriorityClass

## 9. What Is Priority in Kubernetes?

Priority determines the importance of a Pod relative to other Pods in the cluster.

When resources are insufficient, Kubernetes can use Pod priority to decide which Pods should be scheduled first and which lower-priority Pods can be removed to make room for higher-priority Pods.

**Example use cases:**
- Payment applications.
- Critical production APIs.
- Monitoring applications.
- Background batch processing.

## 10. What Is PriorityClass?

PriorityClass is a cluster-scoped Kubernetes resource used to define priority levels for Pods.

It assigns a numerical priority value to a class of workloads.

A higher numerical value means a higher priority.

### PriorityClass YAML

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass

metadata:
  name: high-priority

# Higher numerical value means higher priority
value: 100000

# Prevent normal Pods from using system-reserved priority
globalDefault: false

# Description of this priority class
description: "For critical production applications"
```

### Line-by-Line Explanation

| YAML Field | Explanation |
|---|---|
| `apiVersion` | API version for PriorityClass. |
| `kind` | Identifies the resource as PriorityClass. |
| `metadata.name` | Name assigned to the PriorityClass. |
| `value` | Numerical priority assigned to the class. |
| `globalDefault` | Determines whether this class is used as the default for Pods that do not specify a PriorityClass. |
| `description` | Provides information about the purpose of the PriorityClass. |

**Important:** PriorityClass is a cluster-scoped resource, so it does not belong to any namespace. Its fields such as `value` and `globalDefault` are directly under the resource root, not under `spec`.

## 11. How Do We Assign PriorityClass to a Pod?

After creating the PriorityClass, we can reference it inside the Pod specification using `priorityClassName`.

### Pod YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: payment-app

spec:
  # Assign the previously created PriorityClass
  priorityClassName: high-priority

  containers:
    - name: payment
      image: nginx
```

Here:
- `high-priority` references the PriorityClass created earlier.
- Kubernetes assigns the corresponding numerical priority to the Pod.
- The scheduler considers this priority when scheduling Pods.

## 12. How Does Priority Work During Resource Shortages?

Suppose a worker node has insufficient CPU or memory to schedule additional Pods.

There are two important mechanisms:

**1. Scheduling Priority**

The scheduler considers higher-priority Pods before lower-priority Pods when scheduling pending workloads.

**2. Preemption**

If a high-priority Pod cannot be scheduled because of insufficient resources, Kubernetes may remove lower-priority Pods from a suitable node to make room.

This process is called Pod Preemption.

**Important:** Priority does not guarantee that a Pod will run. If no suitable node can satisfy its scheduling requirements, the Pod can remain Pending.

## 13. What Is Preemption in Kubernetes?

Preemption is a mechanism where Kubernetes removes lower-priority Pods from a node to make room for a higher-priority Pod that cannot otherwise be scheduled.

### Example

Suppose a worker node has the following Pods:

| Pod | Priority | CPU Request |
|---|---:|---:|
| frontend | 100 | 500m |
| backend | 200 | 500m |
| payment | 100000 | 1 CPU |

If there is insufficient CPU capacity to schedule the payment Pod, Kubernetes may preempt lower-priority Pods to make room.

**Important:** Preemption is subject to scheduling feasibility, PodDisruptionBudgets, and other scheduling constraints. Kubernetes does not simply terminate every lower-priority Pod.

## 14. What Are the Important PriorityClass Options?

| Field | Meaning |
|---|---|
| `value` | Numerical priority assigned to the class. |
| `globalDefault` | Makes this the default PriorityClass for Pods that do not specify one. Only one PriorityClass can have this set to true. |
| `description` | Explains the purpose of the PriorityClass. |
| `preemptionPolicy` | Controls whether Pods using this class can preempt lower-priority Pods. |

### preemptionPolicy

There are two options:

**PreemptLowerPriority**

Allows the Pod to preempt lower-priority Pods when necessary.

**Never**

Prevents the Pod from preempting lower-priority Pods. It can still be scheduled ahead of lower-priority pending Pods, but it must wait for resources to become available naturally.

Example:

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 100000
globalDefault: false
preemptionPolicy: Never
description: "High priority without preemption"
```

---

# Part 3: Combining Taints, Tolerations and Priority

## 15. How Do Taints, Tolerations and Priority Work Together?

These three features solve different scheduling problems.

| Feature | Responsibility |
|---|---|
| Taints | Prevent unwanted Pods from running on specific nodes. |
| Tolerations | Allow specific Pods to run on tainted nodes. |
| Priority | Determines the importance of Pods during scheduling and potential preemption. |

### Production Example

Suppose a company has dedicated worker nodes for critical payment applications.

**Step 1: Apply a taint to the dedicated worker node.**

```bash
kubectl taint nodes worker-1 workload=payment:NoSchedule
```

**Step 2: Create a PriorityClass for payment applications.**

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: payment-priority
value: 100000
globalDefault: false
description: "For critical payment workloads"
```

**Step 3: Create a Pod with a matching toleration and priority.**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: payment-app

spec:
  priorityClassName: payment-priority

  tolerations:
    - key: workload
      operator: Equal
      value: payment
      effect: NoSchedule

  containers:
    - name: payment
      image: nginx
```

### What Happens?

1. The worker node has a taint: `workload=payment:NoSchedule`.
2. Normal Pods without a matching toleration cannot be scheduled on that node.
3. The payment Pod has a matching toleration, so it is allowed to run there.
4. Its PriorityClass assigns it a higher scheduling priority.
5. If resources are insufficient, Kubernetes can consider preemption of lower-priority Pods, subject to scheduling constraints.

**Important:** Toleration allows the Pod onto the node, while Priority determines its scheduling importance. Priority alone does not bypass taints.

## 16. Final Comparison

| Feature | What It Controls | Applied At |
|---|---|---|
| Node Selector | Node selection using exact-match labels. | Pod |
| Node Affinity | Advanced node selection. | Pod |
| Pod Affinity | Placement near matching Pods. | Pod |
| Pod Anti-Affinity | Placement away from matching Pods. | Pod |
| Taints | Repel unwanted workloads. | Node |
| Tolerations | Allow Pods onto tainted nodes. | Pod |
| PriorityClass | Scheduling importance and preemption priority. | Cluster-scoped resource, referenced by Pod |

**Interview takeaway:**

- Node Affinity decides which nodes are suitable.
- Pod Affinity decides where Pods should run relative to other Pods.
- Taints prevent unwanted Pods from running on specific nodes.
- Tolerations allow selected Pods to run on tainted nodes.
- Priority determines which Pods are more important during scheduling and potential preemption.