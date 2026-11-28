
# VPA Interview Questions

## 1. What is VPA?

VPA (Vertical Pod Autoscaler) automatically adjusts CPU and memory resource requests (and optionally limits, depending on configuration) for containers based on their resource usage.

## 2. What is the difference between HPA and VPA?

| HPA | VPA |
|---|---|
| Horizontal Pod Autoscaler | Vertical Pod Autoscaler |
| Increases/decreases Pod replicas | Adjusts CPU and memory allocation |
| Scales out/in | Scales up/down |
| Uses CPU, memory, custom metrics | Uses historical and current resource usage |
| Creates or removes Pods through workload controllers | May require Pod recreation to apply resource changes |

## 3. When do we use HPA vs VPA?

| HPA | VPA |
|---|---|
| High traffic applications | Applications with unpredictable resource requirements |
| Web applications and APIs | Memory-intensive applications |
| Microservices with multiple replicas | Applications needing right-sized CPU/memory |
| Workloads needing horizontal scalability | Workloads where changing replica count is less useful |

## 4. How does Kubernetes handle Node Autoscaling?

1. HPA increases the number of Pods.
2. Kubernetes Scheduler tries to schedule the new Pods.
3. If insufficient node resources exist, Pods remain Pending.
4. Cluster Autoscaler detects unschedulable Pods.
5. It requests additional worker nodes from the cloud provider.
6. New nodes join the cluster and Scheduler places Pods on them.

## 5. How does Node Autoscaling work in AWS EKS?

In EKS, node autoscaling is commonly handled using:

- Cluster Autoscaler
- Karpenter

These components automatically provision or remove worker nodes based on workload requirements and available cluster capacity.

## 6. Is VPA available by default in Kubernetes?

No. Unlike HPA, VPA is not included in the default Kubernetes installation. It must be installed separately using its CRDs and controller components.


# VPA Architecture and Working

## 7. Explain the Architecture of VPA and Its Step-by-Step Working.

### Step-by-Step Working

**1. Metrics Server**

Collects CPU and memory usage from Kubelets and exposes them through the Kubernetes Metrics API.

**2. API Server**

Provides access to metrics and workload information to VPA components.

**3. VPA Recommender**

- Fetches resource usage data.
- Analyses historical and current CPU/memory consumption.
- Calculates `LowerBound`, `Target` and `UpperBound` recommendations.
- Updates the VPA resource status.

**4. VPA Updater**

- Compares the existing Pod resource allocation with the recommendations.
- If an update is necessary, it decides whether the Pod should be evicted.

**5. Pod Eviction**

The VPA Updater evicts the existing Pod through the Kubernetes Eviction API.

**6. Workload Controller**

Deployment Controller (through its ReplicaSet) or StatefulSet Controller detects the missing Pod and creates a replacement.

**7. VPA Admission Controller**

Intercepts the new Pod admission request and modifies its CPU/memory requests and limits according to the VPA recommendation and policy.

**8. New Pod**

The new Pod starts with the updated resource configuration.
