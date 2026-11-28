# VPA Commands

## 1. VPA Operations

| Operation | Command |
|---|---|
| List VPAs in the current namespace | `kubectl get vpa` |
| List VPAs across all namespaces | `kubectl get vpa -A` |
| Describe a VPA | `kubectl describe vpa nginx-vpa` |
| Get complete VPA YAML | `kubectl get vpa nginx-vpa -o yaml` |
| Watch VPA changes | `kubectl get vpa -w` |

## 2. VPA Component Logs

```bash
kubectl logs deployment/vpa-recommender -n kube-system
kubectl logs deployment/vpa-updater -n kube-system
kubectl logs deployment/vpa-admission-controller -n kube-system
```

## 3. Inspect VPA Recommendations

```bash
kubectl describe vpa nginx-vpa
```

The most important section is **Recommendation**.

Example:

```text
Recommendation:
  Container Recommendations:
    Container Name: nginx

    Lower Bound:
      Cpu:     100m
      Memory:  128Mi

    Target:
      Cpu:     250m
      Memory:  512Mi

    Upper Bound:
      Cpu:     500m
      Memory:  1Gi

    Uncapped Target:
      Cpu:     300m
      Memory:  768Mi
```

### What do these values mean?

| Field | Meaning |
|---|---|
| LowerBound | Minimum recommended resource level |
| Target | Recommended CPU and memory requests |
| UpperBound | Maximum recommended resource level |
| UncappedTarget | Recommendation based on actual usage before applying `minAllowed` and `maxAllowed` policy boundaries |

**Important:** These are recommendation values, not necessarily the current resources configured in your Deployment.

## 4. VPA Updater and Pod Eviction

The Updater compares the current Pod resource requests with the VPA recommendations.

Using the previous example:

| Current resource request | VPA boundary | Expected behaviour |
|---|---|---|
| CPU `50m` | LowerBound `100m` | Candidate for eviction/update |
| CPU `250m` | Within `100m–500m` | Normally no boundary-based eviction |
| CPU `800m` | UpperBound `500m` | Candidate for eviction/update |

The Updater does not simply evict a Pod because a measured usage value crosses a boundary. It evaluates the Pod's current resource requests against the VPA recommendation and update policy. Actual update behaviour also depends on the configured VPA update mode and eviction constraints.
