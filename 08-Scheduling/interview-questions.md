# Kubernetes Scheduling – Interview Questions

## 1. What is a Node Selector in Kubernetes, and why do we use it?

Node Selector is a Kubernetes scheduling mechanism that allows us to schedule a Pod on a specific node based on the labels assigned to that node.

## 2. What happens if we configure a Node Selector, but no Kubernetes node matches the specified label?

If no node matches the Node Selector criteria, Kubernetes will not schedule the Pod on any node.

The Pod will remain in the Pending state.

## 3. Where do we define Node Selector in Kubernetes, and how does it help the Kubernetes Scheduler?

We define Node Selector at the Pod specification level, inside the `spec` section of the Pod YAML file.

The Kubernetes Scheduler checks the Node Selector requirements before assigning the Pod to a worker node.

## 4. What is Node Affinity in Kubernetes, and how is it different from Node Selector?

Node Affinity is an advanced scheduling mechanism that provides more flexible control over Pod scheduling.

Node Selector supports only exact-match selection, whereas Node Affinity supports operators such as `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, and `Lt`.

## 5. Can we use AND or OR conditions in Node Selector?

Node Selector supports only the AND condition.

If we define multiple key-value pairs under `nodeSelector`, the node must satisfy all the conditions to be selected.

## 6. What is a Taint in Kubernetes, and why do we use it?

A Taint is a mechanism in Kubernetes that allows us to restrict which Pods can be scheduled on a particular node.

Taints repel Pods from a node unless they have a matching toleration.

- **Taint:** Repels Pods from a node unless they have a matching toleration.
- **Toleration:** Allows a Pod to tolerate a matching taint.

## 7. What are the three effects of Taints in Kubernetes, and how do they work?

Kubernetes provides three types of Taint effects:

### 1. NoSchedule

**Scheduling restriction**

- Kubernetes will not schedule new Pods on this node unless they tolerate the taint.
- Existing Pods will continue running.

### 2. PreferNoSchedule

**Soft restriction**

- Kubernetes tries to avoid scheduling Pods on this node.
- If no better node is available, it may still schedule Pods there.

### 3. NoExecute

**Scheduling + eviction**

- New Pods without matching tolerations will not be scheduled.
- Existing Pods without matching tolerations will be evicted from the node.

**Important interview point:**

- NoSchedule → Blocks new Pods.
- PreferNoSchedule → Tries to avoid new Pods.
- NoExecute → Blocks new Pods and evicts existing non-tolerating Pods.

## 8. What is Toleration in Kubernetes, and why do we use it?

Toleration is a mechanism in Kubernetes that allows a Pod to tolerate a matching Taint on a node.

In simple words:

- Taint is applied to a Node to repel Pods.
- Toleration is defined in a Pod to allow it to tolerate that Taint.

## 9. At which level do we define Tolerations in Kubernetes?

We define Tolerations at the Pod specification level, inside the `spec` section of the Pod YAML file.

## 10. What is tolerationSeconds, and why do we use it?

`tolerationSeconds` defines how long a Pod can remain on a node after a matching `NoExecute` Taint is applied.

## 11. What is the purpose of the Operator field in Kubernetes Tolerations?

The Operator defines how Kubernetes should compare the Taint key and value with the Pod's Toleration.

There are two commonly used operators:

### 1. Equal

It checks whether the key and value of the Taint match the key and value in the Toleration.

### 2. Exists

It checks whether a Taint with the specified key exists. It does not check the value.

## 12. Can we use Taints and Tolerations to schedule a Pod on a specific node?

No. Taints and Tolerations alone do not guarantee that a Pod will run on a particular node.

For that, we need to use Node Selector or Node Affinity rules.

Their primary purpose is to control which Pods are allowed to schedule on a node.

## 13. What is Node Affinity in Kubernetes, and why do we use it?

Node Affinity is an advanced version of Node Selector in Kubernetes. It allows us to control Pod scheduling on worker nodes based on node labels.

Node Selector supports only exact-match selection, whereas Node Affinity provides more flexibility by supporting operators such as `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, and `Lt`.

We use Node Affinity when we want to schedule Pods on specific nodes based on complex conditions or preferences.

## 14. What are the types of Node Affinity?

There are two main types of Node Affinity:

### 1. requiredDuringSchedulingIgnoredDuringExecution

- This is a mandatory rule.
- The Pod must be scheduled on a node that satisfies the specified conditions.
- If no matching node is available, the Pod remains Pending.

### 2. preferredDuringSchedulingIgnoredDuringExecution

- This is a preference-based rule.
- Kubernetes tries to schedule the Pod on a matching node.
- If no matching node is available, it can schedule the Pod on another suitable node.

**Understanding the terminology:**

- `required` = Mandatory condition.
- `preferred` = Best-effort preference.
- `DuringScheduling` = Rule is evaluated during scheduling.
- `IgnoredDuringExecution` = Changes to node labels after scheduling do not automatically evict the running Pod.

## 15. What is Pod Affinity in Kubernetes, and why do we use it?

Pod Affinity is a Kubernetes scheduling mechanism that allows us to schedule a Pod based on the presence of other Pods running in the same topology domain.

In simple words, Pod Affinity means: I want my Pod to run close to another particular Pod.

**Example:**

Suppose we have a Frontend application and a Redis cache application. We want the Frontend Pod to run in the same availability zone as the Redis Pod to reduce network latency.

## 16. What is Pod Anti-Affinity in Kubernetes, and why do we use it?

Pod Anti-Affinity is a scheduling mechanism that tells Kubernetes to avoid placing a Pod in the same topology domain as another matching Pod.

In simple words, Pod Anti-Affinity means: I don't want my Pod to run close to another particular Pod.

**Example:**

Suppose we have three replicas of a Redis application.

We don't want all three Redis Pods running on the same worker node because if that node fails, all three replicas could become unavailable.

## 17. What are the types of Pod Affinity and Anti-Affinity?

Both Pod Affinity and Pod Anti-Affinity have two types:

| Type | Explanation |
|---|---|
| `requiredDuringSchedulingIgnoredDuringExecution` | Mandatory condition. Kubernetes must satisfy the rule before scheduling the Pod. |
| `preferredDuringSchedulingIgnoredDuringExecution` | Preference-based condition. Kubernetes tries to satisfy the rule but can schedule elsewhere if necessary. |

The same two types apply to both Pod Affinity and Pod Anti-Affinity.

## 18. What is a Topology Key, and why do we use it in Pod Affinity and Anti-Affinity?

**Answer:**

Topology Key tells Kubernetes the level at which Pods should be considered close together or separated.

It is based on labels assigned to nodes.

Common topology keys are:

| Topology Key | Meaning |
|---|---|
| `kubernetes.io/hostname` | Individual worker node |
| `topology.kubernetes.io/zone` | Availability Zone |
| `topology.kubernetes.io/region` | Cloud region |

## 19. What is the difference between Node Affinity, Pod Affinity and Pod Anti-Affinity?

| Feature | Purpose | Example |
|---|---|---|
| Node Affinity | Select nodes based on node labels. | Run on production nodes. |
| Pod Affinity | Run close to matching Pods. | Frontend close to Redis. |
| Pod Anti-Affinity | Avoid matching Pods. | Redis replicas on different nodes. |

## 20. What is Pod Priority, and why do we use it in Kubernetes?

Pod Priority is a mechanism in Kubernetes that assigns importance to Pods.

When multiple Pods are waiting for scheduling and cluster resources are limited, Kubernetes gives preference to higher-priority Pods over lower-priority Pods.

**Example:**

Suppose we have three applications:

- Payment application – High priority.
- Frontend application – Medium priority.
- Testing application – Low priority.

Kubernetes considers their priority during scheduling and may use preemption when necessary.

## 21. What is PriorityClass, and where do we define it?

PriorityClass is a cluster-level Kubernetes resource used to define the priority value of Pods.

We create a PriorityClass separately and then reference its name inside the Pod specification using `priorityClassName`.

## 22. What is Pod Preemption, and why do we use it?

Preemption is a mechanism in Kubernetes that allows a higher-priority Pod to get scheduled by removing lower-priority Pods from a node when resources are insufficient.

## 23. Which resources does Kubernetes consider when deciding whether a Pod can be scheduled or whether preemption is required?

Kubernetes primarily considers the resource requests of Pods and the available allocatable resources on a node.

The important resources are:

| Resource | Explanation |
|---|---|
| CPU | CPU cores required by the Pod. |
| Memory | RAM required by the Pod. |
| Ephemeral Storage | Local temporary storage required by the Pod. |
| Extended Resources | Special resources such as GPUs. |

## 24. What is preemptionPolicy in PriorityClass, and what are its types?

`preemptionPolicy` defines whether a Pod with a particular PriorityClass is allowed to preempt lower-priority Pods.

There are two possible values:

| Policy | Explanation |
|---|---|
| `PreemptLowerPriority` | Allows the Pod to preempt lower-priority Pods when required. |
| `Never` | Does not allow the Pod to preempt other lower-priority Pods. |

QOS vs Preemption
- Preemption is performed by the scheduler to make room for a higher-priority Pod.
- QoS classification helps Kubernetes determine which Pods are more vulnerable during node-pressure eviction.
- QoS does not determine Pod scheduling priority.