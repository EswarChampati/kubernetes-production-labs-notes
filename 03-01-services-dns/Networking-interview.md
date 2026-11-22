# Kubernetes Networking — Interview Questions and Answers

## 1. What Is a Network Namespace?

**Problem:** Containers need network isolation so that different Pods can have their own IP addresses, interfaces, routing tables, and network connections.

**How it solves the problem:** A Linux network namespace provides an isolated network environment. Containers within the same Pod normally share one network namespace.

**Interview answer:** A network namespace isolates a Pod's network stack, allowing it to have its own IP address, network interfaces, routes, and connections.

## 2. What Is a Virtual Ethernet (veth) Pair?

**Problem:** A Pod's isolated network namespace needs a connection to the node's networking.

**How it solves the problem:** A veth pair creates two connected virtual network interfaces. One end can be placed inside the Pod's network namespace, while the other connects to the node's networking.

**Interview answer:** A veth pair acts like a virtual Ethernet cable connecting a Pod's network namespace to the node's networking, allowing packets to travel between them.

Note: Not every networking implementation uses the same interface topology; the exact setup depends on the CNI implementation.

## 3. What Is CNI?

**Problem:** Kubernetes needs a standard mechanism for configuring networking when Pods are created.

**How it solves the problem:** The Container Network Interface (CNI) defines how container runtimes invoke networking plugins to configure interfaces, IP addresses, routes, and connectivity.

**Interview answer:** CNI is a standard interface for container networking plugins. Implementations such as Calico, Cilium, and kindnet provide Pod networking capabilities.

## 4. How Does DNS Resolution Work in Kubernetes?

**Problem:** Pod IP addresses can change when Pods are recreated, so applications should not depend on hardcoded Pod IP addresses.

**How it solves the problem:** Kubernetes DNS, commonly provided by CoreDNS, resolves Service names to their corresponding Service IP addresses.

**Interview answer:** When an application accesses a Service by name, its DNS resolver queries the cluster DNS server, usually CoreDNS. CoreDNS resolves the name to the Service IP, and Kubernetes networking forwards traffic to an eligible backend Pod.

## 5. How Do These Networking Components Work Together?

**Problem:** Pods need isolated network environments but must also communicate with other Pods and Services.

**How it solves the problem:**

- **Network namespace:** Provides network isolation for a Pod.
- **veth pair or another networking mechanism:** Connects the Pod to the node network.
- **CNI implementation:** Configures Pod interfaces, addresses, and connectivity.
- **CoreDNS:** Resolves Kubernetes Service names.
- **Service networking data plane:** Routes traffic to eligible backend Pods.

**Interview answer:** A Pod runs in a network namespace with its own IP address. The CNI implementation configures connectivity between the Pod and the cluster network. When an application accesses a Service by name, CoreDNS resolves the name to the Service IP, and the networking data plane forwards traffic to a backend Pod.

## 6. How Does Pod-to-Pod Communication Work in Kubernetes?

Pods can communicate using their IP addresses when network policies and routing allow the connection.

In a typical cluster:

1. Each Pod receives an IP address.
2. The CNI implementation configures Pod networking.
3. The source Pod sends packets to the destination Pod IP.
4. The networking implementation delivers the packets to the destination Pod, potentially across nodes.

Applications usually use a Service name instead of directly depending on a Pod IP when communicating with a replicated application.

## 7. How Do Two Containers Communicate Within the Same Pod?

Containers in the same Pod share a network namespace and the Pod's IP address.

They can communicate through `localhost` or `127.0.0.1` using the appropriate port.

For example, if one container listens on port 8080, another container in the same Pod can connect to:

```text
http://localhost:8080
```

They do not need separate Pod IP addresses or network routing between themselves because they share the same network stack.

**Important:** Containers must use different listening ports when binding to the same IP address, unless the applications intentionally share a socket through a supported mechanism.
