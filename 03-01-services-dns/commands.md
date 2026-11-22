# Kubernetes Services, DNS, and Networking Commands

## 1. EndpointSlices

```bash
kubectl get endpointslices
# Lists EndpointSlices in the current namespace.

kubectl get endpointslices -o wide
# Displays EndpointSlices in a wider output format.

kubectl describe endpointslice <endpointslice-name>
# Displays details about a specific EndpointSlice.

kubectl get endpointslices -A
# Lists EndpointSlices across all namespaces.

kubectl get endpointslices -n <namespace>
# Lists EndpointSlices in a specified namespace.

kubectl get endpointslices -l kubernetes.io/service-name=<service-name>
# Lists EndpointSlices associated with a specific Service.

kubectl get endpointslices -n <namespace> -o yaml
# Displays EndpointSlice configuration and endpoint details.
```

## 2. Services

```bash
kubectl get services
# Lists Services in the current namespace.

kubectl get svc
# Short form for listing Services.

kubectl get services -o wide
# Displays Services with additional networking information.

kubectl describe service <service-name>
# Displays Service details, selectors, ports, endpoints, and events.

kubectl get services -A
# Lists Services across all namespaces.

kubectl get services -n <namespace>
# Lists Services in a specified namespace.

kubectl get services -w
# Watches Service changes continuously.

kubectl get service <service-name> -o json
# Displays the complete Service resource in JSON format.

kubectl get service <service-name> -o yaml
# Displays the Service configuration in YAML format.

kubectl delete service <service-name> -n <namespace>
# Deletes a specific Service from the specified namespace.

kubectl delete services --all
# Deletes all Services in the current namespace.
```

## 3. Create a Temporary Curl Client

```bash
kubectl run curl-client \
  --image=curlimages/curl:8.12.1 \
  --restart=Never \
  --command -- sleep 3600
# Creates a temporary Pod and keeps its container running for one hour.
# This allows time to execute network troubleshooting commands.
```

## 4. Execute Commands Inside a Pod

```bash
kubectl exec -it curl-client -- sh
# Opens a shell in the curl-client Pod, if the image supports it.

kubectl exec -it curl-nginx-pod -c curl-container -- sh
# Opens a shell in the specified container inside the Pod.

kubectl exec curl-client -- nslookup <service-name>
# Tests DNS resolution from the curl-client Pod, if nslookup is available.

kubectl exec curl-client -- curl -v http://<service-name>:<service-port>
# Tests HTTP connectivity to a Service.

kubectl exec curl-client -- curl -v http://<service-name>.<namespace>.svc.cluster.local:<service-port>
# Tests connectivity using the fully qualified Service DNS name.
```

## 5. DNS Troubleshooting

```bash
kubectl get pods -n kube-system
# Lists system Pods, including CoreDNS Pods when deployed in this namespace.

kubectl get services -n kube-system
# Lists system Services, including the cluster DNS Service when present.

kubectl get configmap coredns -n kube-system -o yaml
# Inspects the CoreDNS configuration when the ConfigMap is named coredns.

kubectl logs -n kube-system deployment/coredns
# Displays CoreDNS Deployment logs when available.

kubectl exec curl-client -- cat /etc/resolv.conf
# Displays the DNS resolver configuration inside the Pod.
```

## 6. Port Forwarding

```bash
kubectl port-forward pod/<pod-name> 8080:80
# Forwards local port 8080 to port 80 on the specified Pod.

kubectl port-forward service/<service-name> 8080:80
# Forwards local port 8080 to Service port 80.

kubectl port-forward deployment/<deployment-name> 8080:80
# Forwards local port 8080 to port 80 through a Deployment's Pods.
```

Access the application at `http://localhost:8080` while port forwarding is active.

## 7. Inspect Networking Resources

```bash
kubectl get pods -o wide
# Displays Pod IP addresses and node placement.

kubectl get nodes -o wide
# Displays node IP addresses and additional details.

kubectl get networkpolicies -A
# Lists NetworkPolicies across all namespaces.

kubectl get services,endpointslices
# Lists Services and EndpointSlices in the current namespace.

kubectl get events -A
# Lists events across all namespaces for troubleshooting.
```

## Important Notes

- `kubectl get endpointslices` displays EndpointSlices, which contain endpoint information for Services.
- A Service with no eligible endpoints may be caused by selector mismatches, missing Pods, or readiness problems.
- DNS resolution and network connectivity are separate checks. A name can resolve successfully while the application connection still fails.
- Commands that use `nslookup`, `curl`, or `sh` require those utilities to be present in the container image.
