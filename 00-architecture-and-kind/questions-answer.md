# Kubernetes Interview Questions and Answers

## 1. What Is Docker? What Are Its Alternatives?

Docker is a containerization platform used to build, package, and run applications with their dependencies in isolated containers.

Common alternatives and related technologies:

- **Podman:** A daemonless container engine that supports rootless containers.
- **containerd:** An industry-standard container runtime used by many container platforms, including Kubernetes.
- **CRI-O:** A container runtime designed specifically for Kubernetes.

Note: These tools have different roles; containerd and CRI-O are primarily runtimes, while Docker and Podman provide broader container-management workflows.

## 2. What Is Kubernetes, and How Does It Help Manage Containers?

Kubernetes is an open-source container orchestration platform used to deploy, scale, and manage containerized applications.

It helps address common operational challenges:

- **High availability:** Multiple nodes and replicas reduce single points of failure.
- **Self-healing:** Controllers help replace failed Pods and maintain the desired replica count.
- **Scaling:** Horizontal Pod Autoscaler (HPA) can scale workloads based on configured metrics.
- **Resource management:** Requests, limits, and scheduling policies help allocate resources.
- **Rolling updates:** Deployments support controlled application updates and rollbacks.

## 3. What Are Control-Plane and Worker Nodes?

**Control Plane:** Manages the cluster, processes API requests, schedules Pods, and maintains the desired state.

**Worker Node:** Runs application workloads inside Pods.

In simple terms, the control plane manages the cluster, while worker nodes execute application workloads.

## 4. What Is a Reconciliation Loop?

A reconciliation loop is a continuous process in which Kubernetes controllers compare the desired state with the observed state and take action to reduce differences.

The main steps are:

1. **Observe:** Check the current state.
2. **Compare:** Identify differences from the desired state.
3. **Act:** Create, update, or delete resources as needed.
4. **Repeat:** Continue monitoring and reconciling.

Example: If a Deployment requires three replicas but only two are available, Kubernetes attempts to create another Pod.

## 5. What Are Kubernetes Objects and `spec`?

A Kubernetes object is a persistent record representing a resource in the cluster.

Examples: Pod, Deployment, Service, ConfigMap, and Secret.

The `spec` field defines the desired configuration of an object, such as the container image or number of replicas.

The `status` field reports the observed state.

## 6. What Are Kind and kubectl?

**Kind:** A tool for running local Kubernetes clusters using Docker containers as nodes. It is useful for learning, testing, and CI pipelines.

Alternatives include Minikube, k3d, Docker Desktop Kubernetes, and MicroK8s.

**kubectl:** The command-line tool used to communicate with and manage a Kubernetes cluster through the API Server.

Other management interfaces include K9s, Lens, OpenLens, Headlamp, and the OpenShift CLI (`oc`).

## 7. What Is the Difference Between `cluster.yaml`, `~/.kube/config`, and etcd?

- **`cluster.yaml`:** In this repository, it defines the Kind cluster configuration, such as the cluster name and node roles.
- **`~/.kube/config`:** Stores cluster connection details, API server addresses, credentials, and contexts used by kubectl.
- **etcd:** Stores Kubernetes cluster state persistently as a distributed key-value store.

## 8. What Happens if a Control-Plane Node Becomes Unavailable?

- **Single control plane:** Cluster management and normal scheduling stop if the API Server becomes unavailable. Existing workloads may continue running on worker nodes.
- **HA control plane:** Remaining healthy control-plane nodes can continue operating if etcd quorum and the API endpoint remain available.

## 9. Why Separate Control-Plane and Worker Nodes?

Separating the roles isolates cluster-management components from application workloads, improves security and resource management, and allows workload capacity to scale independently.

## 10. What Are the Common Node Statuses?

- **Ready:** The node is healthy and can accept Pods, subject to scheduling rules.
- **NotReady:** The node is unhealthy or cannot report that it is ready.
- **SchedulingDisabled:** The node has been cordoned, preventing new Pods from being scheduled on it. Existing Pods may continue running.
- **Unknown:** The control plane cannot determine the node's current status, often because heartbeats are missing.

Note: `SchedulingDisabled` is a display indicator, not an actual Kubernetes node condition.

## 11. What Are the Common Pod Phases?

- **Pending:** The Pod has been accepted but is waiting for scheduling or for its containers to be set up.
- **Running:** The Pod is bound to a node, and its containers have been created. At least one container is running or starting/restarting.
- **Succeeded:** All containers completed successfully.
- **Failed:** All containers have terminated, and at least one terminated unsuccessfully.
- **Unknown:** Kubernetes cannot determine the Pod's state, often because of communication problems with the node.

Note: These are Pod phases. Values such as `CrashLoopBackOff` are container waiting reasons, not Pod phases.