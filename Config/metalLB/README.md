# MetalLB on Kubernetes Kind

## 1. Objective

Understand how MetalLB provides load-balancer IP allocation and external IP advertisement for Kubernetes Services in a self-managed `kind` cluster.

## 2. Lab Environment

- Kubernetes distribution: kind
- Cluster: k8s-lab
- Nodes: 1 control plane and 2 workers
- Container runtime: Docker
- Networking: Docker bridge network
- MetalLB mode: Layer 2

## 3. Architecture

MetalLB consists of a controller Deployment and a speaker DaemonSet.

The controller allocates IP addresses to eligible LoadBalancer Services from configured IPAddressPools. Speakers advertise allocated IPs through Layer 2 or BGP, depending on the configuration.

Kubernetes Service networking forwards traffic to matching Pod endpoints.

## 4. Configuration Resources

### IPAddressPool

Defines the IP addresses available for allocation to LoadBalancer Services.

### L2Advertisement

Associates an IP pool with Layer 2 announcement behavior.

### Deployment

Creates and maintains the desired number of application Pods.

### LoadBalancer Service

Provides a stable Service endpoint and requests an external IP from MetalLB.

## 5. Traffic Flow

1. Create an application Deployment and LoadBalancer Service.
2. Kubernetes stores the Service.
3. MetalLB allocates an available IP address.
4. An eligible speaker advertises the address.
5. Network traffic reaches the announcing node if the address is reachable.
6. Kubernetes forwards traffic to the application's ready endpoints.

## 6. Validation

- Verify MetalLB controller and speaker Pods.
- Verify the IPAddressPool and L2Advertisement.
- Verify the Service's EXTERNAL-IP.
- Verify Pod readiness and Service endpoints.
- Test application connectivity.
- Distinguish successful IP allocation from actual network reachability.

## 7. Important Limitations

The kind cluster runs inside Docker networking. An IP allocated from the kind Docker subnet is not automatically reachable from the Windows host or the corporate LAN.

Validate the IP range for conflicts before use. Do not advertise addresses on a corporate network without authorization.

## 8. Learning Outcomes

- Understand Kubernetes LoadBalancer Services.
- Explain MetalLB controller and speaker responsibilities.
- Configure MetalLB custom resources.
- Understand Layer 2 address advertisement.
- Troubleshoot IP allocation, Service endpoints and network reachability.