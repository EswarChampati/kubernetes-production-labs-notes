# Kubernetes Deployments, ReplicaSets, Rollouts, and DaemonSets — Interview Questions

## 1. What Is a Deployment, and What Problems Does It Solve Compared with a Pod?

A Deployment is a Kubernetes workload resource that manages application replicas through ReplicaSets.

It provides:
- Self-healing through ReplicaSets.
- Scaling by changing the desired replica count.
- Rolling updates when the Pod template changes.
- Rollback to previous Deployment revisions.

A Pod is the smallest deployable unit, whereas a Deployment manages the application's lifecycle.

## 2. Why Do We Have Both Deployments and ReplicaSets?

They have different responsibilities.

- **ReplicaSet:** Maintains the desired number of matching Pods.
- **Deployment:** Manages ReplicaSets, coordinates rolling updates, and maintains rollout history for supported revisions.

A Deployment typically creates a new ReplicaSet when its Pod template changes and gradually replaces the old Pods.

## 3. What Is a Kubernetes Controller?

A Kubernetes controller continuously compares the desired state with the observed state and takes action to bring them closer together. This process is called a reconciliation loop.

Example: A Deployment requests three replicas. If fewer replicas are available, Kubernetes works to restore the desired state.

## 4. What Is the Difference Between a ReplicaSet and a ReplicaSet Controller?

- **ReplicaSet:** A Kubernetes resource that specifies the desired number of matching Pods and the selector used to identify them.
- **ReplicaSet controller:** The control-plane logic that watches ReplicaSets and Pods and creates or deletes Pods as needed to maintain the desired replica count.

The ReplicaSet defines the desired state; the controller performs the reconciliation.

## 5. Explain the Deployment Controller.

The Deployment controller is a control-plane component that reconciles Deployment resources with their desired state.

For example, if a Deployment requests three replicas, the controller ensures the appropriate ReplicaSet configuration exists and coordinates rollout progress. The ReplicaSet controller then maintains the corresponding Pods.

## 6. What Are Labels and Selectors?

- **Label:** A key-value pair attached to a Kubernetes object.
- **Selector:** A rule used to identify objects with matching labels.

Example:

```yaml
selector:
  matchLabels:
    app: nginx
template:
  metadata:
    labels:
      app: nginx
```

The Deployment's selector must match the labels on the Pods created by its template.

## 7. What Is `apiVersion`?

`apiVersion` identifies the Kubernetes API group and version used to define a resource.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment
```

Here, `apps/v1` is the API group and version used for the Deployment resource.

## 8. What Is the Selector in a Deployment YAML?

The Deployment's selector identifies the Pods managed by its ReplicaSets.

The Pod template defines the labels applied to newly created Pods. The selector must match those labels.

For `apps/v1` Deployments, the selector is required and is generally immutable after creation.

## 9. What Changes Trigger a Deployment Rollout?

A new Deployment revision is normally created when the Deployment's Pod template changes.

Examples:
- Changing the container image.
- Changing environment variables.
- Changing the container command or arguments.
- Changing resource requests or limits.
- Changing Pod-template labels or annotations.

**Important:** Changing only the Deployment's replica count does not normally create a new rollout revision. `kubectl rollout restart` triggers a restart by updating the Pod template.

## 10. When Should We Update Using a Command Versus a YAML Manifest?

### Update the YAML Manifest and Apply It

Preferred for:
- GitOps workflows.
- Version-controlled configuration.
- Reviewed CI/CD deployments.
- Production environments that require traceability and reproducibility.

Example:

```bash
kubectl apply -f deployment.yaml
```

### Update Using an Imperative Command

Useful for:
- Quick manual updates.
- Troubleshooting and demonstrations.
- Specific operational tasks in CI/CD pipelines.

Example:

```bash
kubectl set image deployment/web-app nginx=nginx:1.28
```

For production GitOps workflows, make the corresponding change in the source manifest or repository to avoid configuration drift.

## 11. Explain Pause and Resume in a Deployment Rollout.

Pausing a Deployment allows multiple Pod-template changes to be grouped before Kubernetes starts the rollout for those changes.

Example:

```bash
kubectl rollout pause deployment/web-app

kubectl set image deployment/web-app nginx=nginx:1.28

kubectl set env deployment/web-app APP_ENV=production

kubectl set resources deployment/web-app \
  -c=nginx --requests=cpu=100m,memory=128Mi

kubectl rollout resume deployment/web-app

kubectl rollout status deployment/web-app
```

The rollout starts after the Deployment is resumed, using the accumulated Pod-template changes.

**Important:** Pausing does not roll back changes, and it does not stop already running application containers. Use `kubectl rollout resume` to allow the Deployment controller to progress again.

## 12. Which Workloads Support `kubectl rollout`?

Standard `kubectl rollout` commands support:
- Deployments.
- DaemonSets.
- StatefulSets.

Supported operations depend on the workload type. For example, `status`, `history`, `pause`, and `resume` are not applicable to every resource in the same way.

## 13. What Is a DaemonSet, and How Is It Different from a Deployment?

A DaemonSet ensures that a copy of a Pod runs on each eligible node selected by its scheduling rules.

Common use cases:
- Log collection agents.
- Monitoring agents.
- Node-level networking components.
- Security and observability agents.

### Deployment vs. DaemonSet

| Deployment | DaemonSet |
|---|---|
| Maintains a specified number of Pod replicas. | Runs a Pod on each eligible node. |
| Pods are scheduled according to available capacity and placement rules. | Pods are managed according to node eligibility and DaemonSet scheduling rules. |
| Commonly used for APIs, web applications, and microservices. | Commonly used for node-level agents and services. |
| Scaling usually changes the replica count. | Pod placement generally follows changes in eligible nodes. |

A DaemonSet does not necessarily run on every node in the cluster: node selectors, affinity, taints, tolerations, and other scheduling constraints can limit eligible nodes.
