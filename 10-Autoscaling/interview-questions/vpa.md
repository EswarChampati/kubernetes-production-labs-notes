# VPA Interview Questions

> **Source note:** The supplied VPA interview-question section contained the HPA questions and answers below. They are retained here so none of the supplied material is lost. These questions describe HPA, not VPA. The VPA concepts, configuration and update modes are documented in `../Understanding/vpa.md`.

## 1. What is HPA?

HPA (Horizontal Pod Autoscaler) automatically increases or decreases the number of Pod replicas based on CPU, memory or custom metrics to handle workload demand.

## 2. Explain the architecture and working of HPA in Kubernetes.

Metrics Server collects CPU and memory metrics and exposes them through the Metrics API. The HPA controller compares actual usage with the target defined in the HPA YAML and updates the Deployment's desired replica count through the Scale API. The Deployment controller updates its ReplicaSet, and the ReplicaSet controller creates or deletes Pods to match the desired count.

## 3. What is the HPA scaling formula?

\[
\text{Desired Replicas} =
\left\lceil
\text{Current Replicas}\times
\frac{\text{Current Metric}}{\text{Target Metric}}
\right\rceil
\]

## 4. What happens if HPA has multiple metrics?

HPA calculates the desired replica count independently for each metric and selects the largest recommended replica count.

## 5. Does HPA monitor CPU requests or limits?

HPA CPU utilization is calculated based on CPU requests, not CPU limits.

## 6. Do we need to define CPU requests in Deployment YAML?

Yes. For CPU utilization-based HPA, define CPU requests in the container specification.

## 7. To which Kubernetes resources can we apply HPA?

HPA can target scalable resources that expose the Kubernetes Scale subresource.

| Resource | HPA support |
|---|---|
| Deployment | Yes |
| StatefulSet | Yes |
| ReplicaSet | Yes |

## 8. What happens when HPA reaches maximum replicas?

HPA stops scaling up when the desired replica count reaches `maxReplicas`, even if CPU or memory utilization remains above the target. It marks the condition `ScalingLimited=True`.
