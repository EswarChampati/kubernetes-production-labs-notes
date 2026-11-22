# Kubernetes Jobs and CronJobs — Commands

## 1. Job Commands

### List Jobs

```bash
kubectl get jobs
# Lists Jobs in the current namespace.

kubectl get jobs -A
# Lists Jobs across all namespaces.

kubectl get jobs -n <namespace>
# Lists Jobs in a specific namespace.

kubectl get jobs -w
# Continuously monitors Job status.

kubectl get jobs -o wide
# Displays additional information about Jobs.
```

### Describe a Job

```bash
kubectl describe job <job-name>
# Displays detailed information about a specific Job.
```

Important fields in the output:

| Field | Meaning |
|---|---|
| Name | Job name. |
| Completions | Number of successful completions required. |
| Parallelism | Maximum number of Pods allowed to run simultaneously. |
| Active | Number of currently active Pods. |
| Succeeded | Number of successfully completed Pods. |
| Failed | Number of failed Pods. |
| Events | Errors or issues related to Job execution. |

### Get Pods Associated with a Job

```bash
kubectl get pods -l job-name=<job-name>
# Lists Pods associated with the specified Job.

kubectl get pods -l job-name=<job-name> -o wide
# Displays additional Pod information, including node placement.

kubectl get pods -n <namespace> -l job-name=<job-name>
# Lists Job Pods in a specific namespace.
```

### Get Job Logs

```bash
kubectl logs job/<job-name>
# Retrieves logs from a Pod associated with the Job.

kubectl logs job/<job-name> --all-pods=true
# Retrieves logs from all Pods associated with the Job.

kubectl logs <pod-name>
# Retrieves logs from a specific Job Pod.
```

### Delete a Job

```bash
kubectl delete job <job-name>
# Deletes the specified Job and, by default, its dependent Pods.

kubectl delete job <job-name> -n <namespace>
# Deletes a Job from a specific namespace.

kubectl delete -f job.yaml
# Deletes the Job defined in the YAML file.
```

## 2. CronJob Commands

### List CronJobs

```bash
kubectl get cronjobs
# Lists CronJobs in the current namespace.

kubectl get cronjobs -A
# Lists CronJobs across all namespaces.

kubectl get cj
# Short form for listing CronJobs.

kubectl get cronjobs -n <namespace>
# Lists CronJobs in a specific namespace.

kubectl get cronjobs -w
# Continuously monitors CronJob status.
```

### Describe a CronJob

```bash
kubectl describe cronjob <cronjob-name>
# Displays detailed information about a specific CronJob.
```

Important fields in the output:

| Field | Meaning |
|---|---|
| Schedule | Defines when the CronJob runs. |
| Suspend | Indicates whether the CronJob is paused. |
| Active | Number of currently active Jobs. |
| Last Schedule Time | Time when the CronJob last created a Job. |
| Last Successful Time | Time when a Job last completed successfully. |
| Events | Displays scheduling errors or other issues. |

### Get Jobs Created by a CronJob

```bash
kubectl get jobs -l cronjob-name=<cronjob-name>
# Lists Jobs created by the specified CronJob.

kubectl get pods -l cronjob-name=<cronjob-name>
# Lists Pods carrying the CronJob name label, where available.
```

For more reliable Pod identification, inspect the Jobs and their associated Pods.

### Delete a CronJob

```bash
kubectl delete cronjob <cronjob-name>
# Deletes the CronJob.
# By default, cascading deletion also deletes its dependent Jobs and Pods.

kubectl delete cronjob <cronjob-name> --cascade=foreground
# Deletes the CronJob and waits for dependent resources to be deleted.

kubectl delete cronjob <cronjob-name> --cascade=orphan
# Deletes the CronJob but leaves its dependent Jobs and Pods.
```

**Important:** Deleting a CronJob does not automatically terminate unrelated resources. By default, Kubernetes performs cascading deletion of its dependent Jobs and their Pods. Use `--cascade=orphan` when you want to retain those dependents.

## 3. Create a Job Manually from a CronJob

```bash
kubectl create job manual-job --from=cronjob/<cronjob-name>
# Creates a Job immediately using the CronJob's Job template.
```

This is useful when you want to test a scheduled task without waiting for its next scheduled execution.

## 4. Pause and Resume a CronJob

```bash
kubectl patch cronjob <cronjob-name> -p '{"spec":{"suspend":true}}'
# Suspends future scheduled executions.

kubectl patch cronjob <cronjob-name> -p '{"spec":{"suspend":false}}'
# Resumes future scheduled executions.
```

Suspending a CronJob does not terminate Jobs that are already running.

## 5. Check Job and CronJob YAML

```bash
kubectl get job <job-name> -o yaml
# Displays the complete Job configuration.

kubectl get cronjob <cronjob-name> -o yaml
# Displays the complete CronJob configuration.

kubectl get job <job-name> -o wide
# Displays additional Job information.
```

## 6. Useful Troubleshooting Commands

```bash
# Check all Jobs.
kubectl get jobs -A

# Inspect a specific Job.
kubectl describe job <job-name>

# Check associated Pods.
kubectl get pods -l job-name=<job-name>

# Inspect a failed Pod.
kubectl describe pod <pod-name>

# Check Pod logs.
kubectl logs <pod-name>

# Check previous container logs, if available.
kubectl logs <pod-name> --previous

# Check CronJobs.
kubectl get cronjobs -A

# Inspect CronJob schedule and events.
kubectl describe cronjob <cronjob-name>

# Check cluster events.
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

## Important Reminders

- Job creates and manages Pods until the required successful completions are achieved.
- CronJob creates Jobs based on a schedule.
- Job Controller manages Jobs.
- CronJob Controller manages CronJobs.
- `completions` specifies the required successful executions.
- `parallelism` specifies the maximum concurrent executions.
- `backoffLimit` controls retries after failures.
- `activeDeadlineSeconds` limits the Job's active execution time.
- `ttlSecondsAfterFinished` controls automatic cleanup after completion.
- `concurrencyPolicy` controls overlapping CronJob executions.
- Deleting a CronJob normally cascades to its Jobs and Pods.
