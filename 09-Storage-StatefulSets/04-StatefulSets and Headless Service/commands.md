# Kubernetes StatefulSets and Headless Services – Commands

## 1. StatefulSet Commands

### A. Get / List

```bash
# List StatefulSets in a specific namespace
kubectl get sts -n database

# List StatefulSets across all namespaces
kubectl get sts -A

# Display detailed information
kubectl get sts -o wide -n database

# Watch StatefulSet changes
kubectl get sts -n database -w
```

### B. Describe / YAML

```bash
# Describe StatefulSet
kubectl describe sts postgres -n database

# Display StatefulSet YAML
kubectl get sts postgres -n database -o yaml
```

### C. Create / Update / Delete

```bash
# Create or update StatefulSet
kubectl apply -f statefulset.yaml

# Delete StatefulSet
kubectl delete sts postgres -n database
```

### D. Scaling

```bash
# Scale StatefulSet to 3 replicas
kubectl scale sts postgres --replicas=3 -n database

# Scale down to 2 replicas
kubectl scale sts postgres --replicas=2 -n database
```

### E. Rollout Commands

```bash
# Check rollout status
kubectl rollout status sts/postgres -n database

# Check rollout history
kubectl rollout history sts/postgres -n database

# Restart StatefulSet
kubectl rollout restart sts/postgres -n database
```

### F. Important Fields in Describe

```bash
kubectl describe sts postgres -n database
```

| Field | What to Verify |
|---|---|
| Name | Correct StatefulSet name. |
| Namespace | Correct namespace. |
| Replicas | Desired, current and ready replicas. |
| Selector | Matches Pod labels. |
| Service Name | Correct Headless Service. |
| Pod Management Policy | OrderedReady / Parallel. |
| Update Strategy | RollingUpdate / OnDelete. |
| Volume Claims | PVC templates and storage requests. |
| Pods Status | Ready / Running. |
| Events | Scheduling, PVC or image errors. |

---

## 2. StatefulSet Pod Commands

### A. Get / List

```bash
# List Pods
kubectl get pods -n database

# Display Pod IP and worker node
kubectl get pods -o wide -n database

# Watch Pod status
kubectl get pods -n database -w
```

### B. Describe / Logs

```bash
# Describe a specific StatefulSet Pod
kubectl describe pod postgres-0 -n database

# Display Pod YAML
kubectl get pod postgres-0 -n database -o yaml

# Display Pod logs
kubectl logs postgres-0 -n database

# Follow logs continuously
kubectl logs -f postgres-0 -n database
```

### C. Execute / Delete

```bash
# Enter the PostgreSQL container
kubectl exec -it postgres-0 -n database -- sh

# Execute a command inside the Pod
kubectl exec postgres-0 -n database -- ls -l /

# Delete a specific StatefulSet Pod
kubectl delete pod postgres-0 -n database
```

**Important:** Deleting a StatefulSet Pod does not normally delete its PVC. The StatefulSet Controller recreates the Pod.

---

## 3. Headless Service Commands

### A. Get / List

```bash
# List Services in database namespace
kubectl get svc -n database

# List Services across all namespaces
kubectl get svc -A

# Get a specific Headless Service
kubectl get svc postgres-headless -n database
```

### B. Describe / YAML

```bash
# Describe Headless Service
kubectl describe svc postgres-headless -n database

# Display Service YAML
kubectl get svc postgres-headless -n database -o yaml
```

### C. Create / Delete

```bash
# Create or update Headless Service
kubectl apply -f headless-service.yaml

# Delete Headless Service
kubectl delete svc postgres-headless -n database

# Watch Services
kubectl get svc -n database -w
```

**Important:** Check `CLUSTER-IP` in the output. For a Headless Service, it should display `None`.

---

## 4. EndpointSlice Commands

EndpointSlices show which Pod IPs are registered behind a Service.

### A. Get / List

```bash
# List EndpointSlices
kubectl get endpointslices -n database

# Display additional details
kubectl get endpointslices -o wide -n database

# Display EndpointSlice YAML
kubectl get endpointslices -n database -o yaml
```

### B. Describe

```bash
# Describe a specific EndpointSlice
kubectl describe endpointslice <name> -n database
```

### C. Legacy Endpoints

```bash
# Check legacy Endpoints resource
kubectl get endpoints postgres-headless -n database -o yaml
```

**Important:** EndpointSlice is the preferred API for representing Service endpoints.

---

## 5. Essential PVC Commands

PVCs are already covered in the PersistentVolumes module. Here are the commands most useful when troubleshooting StatefulSets.

```bash
# List PVCs associated with StatefulSet Pods
kubectl get pvc -n database

# Describe a specific StatefulSet PVC
kubectl describe pvc postgres-data-postgres-0 -n database
```

## 6. Essential PV Commands

PV is cluster-scoped. You do not specify a namespace.

```bash
# List all PersistentVolumes
kubectl get pv

# Describe a specific PersistentVolume
kubectl describe pv <pv-name>
```

## 7. Essential StorageClass Commands

StorageClass is cluster-scoped.

```bash
# List StorageClasses
kubectl get sc

# Describe the StorageClass used by the StatefulSet
kubectl describe sc standard
```

---

## 8. StatefulSet DNS Lookup Commands

Assume:

```text
Pod:              postgres-0
Headless Service: postgres-headless
Namespace:        database
```

### A. Full Pod DNS Lookup

```bash
# Resolve postgres-0
nslookup postgres-0.postgres-headless.database.svc.cluster.local
```

### B. Headless Service DNS Lookup

```bash
# Resolve the Headless Service
nslookup postgres-headless.database.svc.cluster.local
```

### C. Check Another Replica

```bash
# Resolve postgres-1
nslookup postgres-1.postgres-headless.database.svc.cluster.local

# Resolve postgres-2
nslookup postgres-2.postgres-headless.database.svc.cluster.local
```

### D. Run DNS Lookup from a Temporary Pod

```bash
kubectl run dns-test \
  --image=busybox:1.36 \
  --restart=Never \
  -it --rm \
  -n database \
  -- nslookup postgres-0.postgres-headless.database.svc.cluster.local
```

### E. Enter an Existing Pod and Test DNS

```bash
# Enter postgres-0
kubectl exec -it postgres-0 -n database -- sh
```

Inside the Pod:

```bash
# Resolve Headless Service
nslookup postgres-headless

# Resolve postgres-0
nslookup postgres-0.postgres-headless

# Resolve postgres-1 using full DNS
nslookup postgres-1.postgres-headless.database.svc.cluster.local
```

### F. Check Pod DNS Configuration

```bash
kubectl exec postgres-0 -n database -- cat /etc/resolv.conf
```

---

## 9. Quick Troubleshooting Commands

| Problem | Command |
|---|---|
| StatefulSet replicas not ready | `kubectl get sts -n database` |
| Pod stuck in Pending | `kubectl describe pod postgres-0 -n database` |
| PVC stuck in Pending | `kubectl describe pvc postgres-data-postgres-0 -n database` |
| Storage provisioning failure | `kubectl describe pvc postgres-data-postgres-0 -n database` |
| Pod scheduling issue | `kubectl describe pod postgres-0 -n database` |
| Headless Service issue | `kubectl describe svc postgres-headless -n database` |
| EndpointSlice issue | `kubectl get endpointslices -n database` |
| DNS resolution issue | `nslookup postgres-0.postgres-headless.database.svc.cluster.local` |
| Application issue | `kubectl logs postgres-0 -n database` |
| Volume mounting issue | `kubectl describe pod postgres-0 -n database` |

---

## 10. Most Important Commands for Interviews

```bash
kubectl get sts -A

kubectl describe sts postgres -n database

kubectl get pods -o wide -n database

kubectl describe pod postgres-0 -n database

kubectl get svc -n database

kubectl get endpointslices -n database

kubectl get pvc -n database

kubectl get pv

kubectl get sc

kubectl exec -it postgres-0 -n database -- sh

kubectl delete pod postgres-0 -n database

kubectl get pods -n database -w

nslookup postgres-0.postgres-headless.database.svc.cluster.local
```