# Kubernetes Node Scheduling

## 1. What Is Node Selector?

Node Selector is the simplest way to schedule a Pod on a specific worker node based on its labels.

### Example

```yaml
spec:
  nodeSelector:
    environment: production
```

Here, the scheduler will consider only those nodes that have the label `environment=production`.

Before scheduling the Pod, Kubernetes checks the labels available on the nodes.

**Limitation:** Node Selector supports only simple exact-match label selection. It does not support advanced expressions such as `In`, `NotIn`, `Exists`, or `DoesNotExist`.

## 2. What Is Node Affinity?

Node Affinity is an advanced scheduling mechanism that allows us to control which nodes can run a particular Pod based on node labels.

It provides more flexible scheduling rules than Node Selector.

### Example: Node Affinity

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx

spec:
  # Configure Node Affinity at Pod specification level
  affinity:
    nodeAffinity:

      # Mandatory scheduling rule
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:

          # At least one nodeSelectorTerm must match
          - matchExpressions:

              # Check the environment label
              - key: environment

                # Allow either production OR staging
                operator: In
                values:
                  - production
                  - staging

  containers:
    # Container configuration
    - name: nginx
      image: nginx
      ports:
        - containerPort: 80
```

### Line-by-Line Explanation

| YAML Field | Explanation |
|---|---|
| `affinity` | Defines scheduling affinity rules. |
| `nodeAffinity` | Applies affinity rules based on node labels. |
| `requiredDuringSchedulingIgnoredDuringExecution` | Mandatory scheduling condition. |
| `nodeSelectorTerms` | Defines alternative groups of matching conditions (OR between terms). |
| `matchExpressions` | Defines label-matching conditions. |
| `key: environment` | Checks the environment label on the node. |
| `operator: In` | Checks whether the label value belongs to the given list. |
| `values` | Specifies allowed values: production or staging. |

**Important:** Within a single `nodeSelectorTerm`, multiple `matchExpressions` must all match (AND). Multiple `nodeSelectorTerms` are alternatives (OR).

## 3. What Are the Different Types of Node Affinity?

There are two main types:

### 1. requiredDuringSchedulingIgnoredDuringExecution

- Mandatory scheduling rule.
- The Pod will be scheduled only on nodes satisfying the configured conditions.
- If no eligible node matches, the Pod remains Pending.
- If node labels change after scheduling, the already-running Pod is not automatically evicted because of this rule.

### 2. preferredDuringSchedulingIgnoredDuringExecution

- Preferred scheduling rule.
- Kubernetes tries to schedule the Pod on nodes that satisfy the configured conditions.
- If no matching node is available, Kubernetes can schedule the Pod on another eligible node.
- It uses a weight to indicate the preference.

Example:

```yaml
affinity:
  nodeAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 80
        preference:
          matchExpressions:
            - key: environment
              operator: In
              values:
                - production
```

Here, Kubernetes gives preference to production nodes, but it can schedule the Pod elsewhere if necessary.

## 4. Important Node Affinity Operators

| Operator | Meaning |
|---|---|
| `In` | Label value must match one of the specified values. |
| `NotIn` | Label value must not match any specified value. |
| `Exists` | Label key must exist on the node. |
| `DoesNotExist` | Label key must not exist on the node. |
| `Gt` | Label value must be numerically greater than the specified value. |
| `Lt` | Label value must be numerically less than the specified value. |

**Note:** `Gt` and `Lt` are used with numeric label values.

## 5. Node Selector vs Node Affinity

| Node Selector | Node Affinity |
|---|---|
| Simple scheduling mechanism. | Advanced scheduling mechanism. |
| Supports exact-match labels. | Supports multiple operators. |
| Cannot define preferred scheduling rules. | Supports required and preferred rules. |
| Simpler YAML configuration. | More flexible YAML configuration. |

**Interview takeaway:** Node Selector is used for simple exact-match node selection, whereas Node Affinity provides advanced scheduling rules based on node labels.