# Kubernetes Deployments, ReplicaSets, Rollouts, and DaemonSets — Commands

## 1. Deployments

```bash
kubectl apply -f deployment.yaml
# Creates or updates a Deployment from a YAML manifest.

kubectl get deployments
# Lists Deployments in the current namespace.

kubectl get deploy
# Short form for listing Deployments.

kubectl describe deployment <deployment-name>
# Displays detailed Deployment information, conditions, and events.

kubectl edit deployment <deployment-name>
# Edits an existing Deployment.

kubectl delete deployment <deployment-name>
# Deletes a Deployment and its managed ReplicaSets and Pods.
```

## 2. ReplicaSets

```bash
kubectl get replicasets
# Lists ReplicaSets in the current namespace.

kubectl get rs
# Short form for listing ReplicaSets.

kubectl describe rs <replicaset-name>
# Displays ReplicaSet details, replica counts, and events.

kubectl delete rs <replicaset-name>
# Deletes a specific ReplicaSet.
```

## 3. Watch Resource Changes

```bash
kubectl get deployments -w
# Watches Deployment changes.

kubectl get rs -w
# Watches ReplicaSet changes.

kubectl get pods -w
# Watches Pod changes.
```

## 4. Get Resources

```bash
kubectl get all
# Lists common Kubernetes resources in the current namespace.
# Note: This does not include every resource type.

kubectl get all -A
# Lists common resources across all namespaces.
```

## 5. Rollout Status and History

```bash
kubectl rollout status deployment/<deployment-name>
# Waits for the Deployment rollout to complete and reports its status.

kubectl rollout history deployment/<deployment-name>
# Displays the Deployment's rollout revision history.

kubectl rollout history deployment/<deployment-name> --revision=2
# Displays details of revision 2, if available.
```

## 6. Rollback and Restart

```bash
kubectl rollout undo deployment/<deployment-name>
# Rolls back to the previous Deployment revision.

kubectl rollout undo deployment/<deployment-name> --to-revision=2
# Rolls back to a specific revision.

kubectl rollout restart deployment/<deployment-name>
# Triggers a rolling restart of the Deployment's Pods.
```

## 7. Pause and Resume a Rollout

```bash
kubectl rollout pause deployment/<deployment-name>
# Pauses the Deployment rollout.

kubectl set image deployment/web-app nginx=nginx:1.28
# Updates the image in the Deployment's Pod template.

kubectl set env deployment/web-app APP_ENV=production
# Updates an environment variable in the Pod template.

kubectl set resources deployment/web-app \
  -c=nginx --requests=cpu=100m,memory=128Mi
# Updates resource requests for the nginx container.

kubectl rollout resume deployment/<deployment-name>
# Resumes a paused Deployment rollout.

kubectl rollout status deployment/<deployment-name>
# Checks the rollout status.
```

**Important:** When a Deployment is paused, multiple Pod-template changes can be grouped before the rollout resumes. The commands above are examples; use the actual container and Deployment names from your manifest.

## 8. Update the Container Image

```bash
kubectl set image deployment/web-app nginx=nginx:1.28
# Updates the nginx container image in the web-app Deployment.

kubectl rollout status deployment/web-app
# Monitors the rollout.

kubectl rollout history deployment/web-app
# Checks rollout history.
```

Alternatively, update the image in the YAML manifest and apply it:

```bash
kubectl apply -f deployment.yaml
```

## 9. DaemonSets

```bash
kubectl get daemonsets
# Lists DaemonSets in the current namespace.

kubectl get ds
# Short form for listing DaemonSets.

kubectl get ds -A
# Lists DaemonSets across all namespaces.

kubectl describe ds <daemonset-name>
# Displays DaemonSet details and events.

kubectl rollout status daemonset/<daemonset-name>
# Checks DaemonSet rollout progress.

kubectl rollout history daemonset/<daemonset-name>
# Displays DaemonSet rollout history.

kubectl rollout undo daemonset/<daemonset-name>
# Rolls back the DaemonSet to a previous revision, if available.

kubectl delete ds <daemonset-name>
# Deletes the specified DaemonSet.
```

## 10. Resource Name Syntax

Both resource references below are valid:

```bash
kubectl describe deployment nginx
kubectl describe deployment/nginx
```

The general formats are:

```text
kubectl <command> <resource-type> <resource-name>
kubectl <command> <resource-type>/<resource-name>
```

Examples of resource short forms:

- `deploy` = `deployment`
- `rs` = `replicaset`
- `ds` = `daemonset`
