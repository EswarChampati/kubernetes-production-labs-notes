# HPA Commands

## 1. HPA Operations

| Operation | Command |
|---|---|
| List HPAs in the current namespace | `kubectl get hpa` |
| List HPAs across all namespaces | `kubectl get hpa -A` |
| Detailed output | `kubectl get hpa -o wide` |
| Describe an HPA | `kubectl describe hpa nginx-hpa` |
| Get HPA YAML | `kubectl get hpa nginx-hpa -o yaml` |
| Watch HPA changes | `kubectl get hpa -w` |
| Create or update an HPA | `kubectl apply -f hpa.yaml` |
| Delete an HPA | `kubectl delete hpa nginx-hpa` |
| Edit an HPA | `kubectl edit hpa nginx-hpa` |

## 2. Describe HPA

```bash
kubectl describe hpa nginx-hpa
```

Check these important fields:

| Field | What to observe |
|---|---|
| Name / Namespace | Correct HPA resource |
| Reference | Target Deployment or StatefulSet |
| Min replicas | Minimum allowed Pods |
| Max replicas | Maximum allowed Pods |
| Replicas | Current and desired replica count |
| Metrics | CPU, memory or custom metrics |
| Targets | Current utilization vs target utilization |
| Conditions | `AbleToScale`, `ScalingActive`, `ScalingLimited` |
| Events | Successful scaling or errors |


kubectl run load-generator \
  --image=busybox:1.36 \
  --restart=Never \
  -- /bin/sh -c \
  "while true; do wget -q -O- http://cpu-app; done"

kubectl delete pod load-generator -n autoscaling-lab

default scaledwn windows is 5 mins so pods come down after 5 mins

kubectl run behavior-load \
  --image=busybox:1.36 \
  --restart=Never \
  -- /bin/sh -c \
  "while true; do wget -q -O- http://behavior-app; done"