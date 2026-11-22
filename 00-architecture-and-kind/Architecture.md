# Kubernetes Architecture and Kind

## 1. What Are the Main Components of Kubernetes?

### Control Plane Components

**API Server (`kube-apiserver`)**
- The main entry point to the Kubernetes cluster.
- Accepts and processes requests from `kubectl` and other components.
- Exposes the Kubernetes API and coordinates access to cluster state.

**etcd**
- A distributed key-value store that persists Kubernetes cluster state.
- Stores information about Kubernetes objects, configurations, and metadata.
- Acts as the source of truth for the cluster's persisted state.

**Controller Manager (`kube-controller-manager`)**
- Runs controllers that continuously monitor the cluster's state.
- Ensures the actual state moves toward the desired state.
- Example: Creates replacement Pods when managed workloads need them.

**Scheduler (`kube-scheduler`)**
- Assigns newly created, unscheduled Pods to suitable worker nodes.
- Considers CPU, memory, scheduling rules, and node constraints.
- Decides which node should run a Pod.

**Cloud Controller Manager (`cloud-controller-manager`)**
- Connects Kubernetes with supported cloud providers such as AWS, Azure, and GCP.
- Manages cloud-related resources, such as load balancers, routes, and node information.
- Mainly used in cloud environments.

### Worker Node Components

**Kubelet**
- An agent that runs on each node.
- Ensures that the Pods assigned to the node run according to their specifications.
- Communicates with the API Server and reports node and Pod status.

**Kube-proxy**
- Implements Kubernetes Service networking on nodes in common cluster configurations.
- Maintains network rules that direct Service traffic to appropriate Pod endpoints.
- Can use iptables or IPVS, depending on configuration. Some clusters use other networking implementations.

### Kubernetes Workload Object

**Pod**
- The smallest deployable unit in Kubernetes.
- Contains one or more containers that share network resources and can share storage.
- Runs an application or part of an application.

---

## 2. Common Production Kubernetes Architectures

### Pattern 1: 1 Control Plane + 2 Workers

**Purpose:** Development, testing, and small non-critical workloads.

- Total: 3 nodes.
- Advantages: Low cost and simple administration.
- Limitation: The control plane is a single point of failure.
- Failure scenario: If the control plane becomes unavailable, normal cluster management stops. Existing workloads may continue running.

### Pattern 2: 3 Control Planes + 2 Workers

**Purpose:** Small production environments requiring control-plane HA.

- Total: 5 nodes, plus an API load balancer or equivalent endpoint.
- Advantages: Can tolerate one control-plane failure when etcd quorum and the API endpoint remain healthy.
- Limitation: Only two workers provide limited workload redundancy and spare capacity.

### Pattern 3: 3 Control Planes + 3 Workers

**Purpose:** Small-to-medium production workloads.

- Total: 6 nodes, plus an API load balancer or equivalent endpoint.
- Advantages: Combines control-plane HA with additional workload capacity.
- Failure scenario: Can tolerate one control-plane failure and potentially one worker failure, provided sufficient capacity remains.
- Benefit: A practical starting point for a self-managed HA cluster.

### Pattern 4: 3 Control Planes + 5 Workers

**Purpose:** Growing production workloads and multiple microservices.

- Total: 8 nodes, plus an API load balancer or equivalent endpoint.
- Advantages: More capacity for replicas, rolling updates, and workload growth.
- Benefit: Additional application capacity without increasing control-plane complexity.

### Pattern 5: 3 Control Planes + 3 Dedicated etcd Nodes + 6 Workers

**Purpose:** Large or business-critical self-managed environments.

- Total: 12 nodes, plus an API load balancer or equivalent endpoint.
- Advantages: Separates control-plane services from the etcd datastore.
- Benefit: A control-plane host failure does not also remove an etcd member on that host.
- Trade-off: Higher cost and operational complexity.

### Important Production Notes

- Three etcd members can tolerate one member failure while maintaining quorum.
- Five etcd members can tolerate two member failures while maintaining quorum.
- An HA control plane does not automatically guarantee application availability.
- Worker capacity, Pod replicas, networking, storage, and failure-domain distribution also matter.
- Managed Kubernetes services usually manage the control plane for you.