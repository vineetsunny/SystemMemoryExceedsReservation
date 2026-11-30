## NetworkAddonsConfigNotReady

PrometheusRule Source: `prometheus-rules-cluster-network-addons-operator` · Alert Severity: `Warning` · Pending Period: `5m` · [Runbook](https://github.com/openshift/runbooks/blob/master/alerts/openshift-virtualization-operator/NetworkAddonsConfigNotReady.md)

---

## Meaning

This alert fires when the NetworkAddonsConfig custom resource (CR) managed by the Cluster Network Addons Operator (CNAO) is not reporting a Ready state.

CNAO is responsible for deploying and managing additional networking components in the cluster, such as Multus, Linux bridge, MACVLAN, and other network-related components.

The alert indicates that one or more networking components managed by CNAO have not reached their expected ready state.

***Expression***

```bash
sum(kubevirt_cnao_cr_ready{namespace="openshift-cnv"} or vector(0)) == 0
```
`kubevirt_cnao_cr_ready` : Metric indicating the readiness state of the CNAO resource.
`or vector(0)`: Provides a zero value when the metric is absent, preventing an empty result from silently avoiding the alert condition.
`sum(...)`: Aggregates the matching readiness metric.
Triggers the alert when the aggregated readiness value is zero.

---

## Impact

Network functionality provided by the affected networking component may be degraded or unavailable.

Depending on the component affected, this can result in:

- Failure to attach additional networks to workloads.
- Pods failing to start or attach to secondary networks.
- Network connectivity issues for workloads using the affected component.
- Network-related workloads remaining in a Pending, ContainerCreating, or CrashLoopBackOff state.
- Incomplete deployment or upgrade of networking components.

The impact depends on which component is unhealthy. The default cluster pod network might continue to function if the affected component provides only additional networking functionality.


---

## Diagnosis

| Step | Commands | What to Look For | Action |
| --- | --- | --- | --- |
| 1. Inspect NetworkAddonsConfig conditions | `oc get networkaddonsconfig cluster -o jsonpath='{.status.conditions}' \| jq .` | Check all conditions, including Available, Progressing, and Degraded. Look for failure messages, reconciliation errors, and names of affected networking components or DaemonSets. | Identify the unhealthy condition and affected component. Use the reported component name for further investigation. |
| 2. Compare DaemonSet desired and ready pod counts | `oc get daemonsets -n openshift-cnv -o custom-columns='NAME:.metadata.name,DESIRED:.status.desiredNumberScheduled,CURRENT:.status.currentNumberScheduled,READY:.status.numberReady,AVAILABLE:.status.numberAvailable,UNAVAILABLE:.status.numberUnavailable'` | Check for mismatches between DESIRED, CURRENT, READY, and AVAILABLE counts. A mismatch may indicate missing, unscheduled, or unhealthy pods. | Identify the affected DaemonSet and investigate why the expected pods are not scheduled or ready. |
| 3. Check CNAO operator and networking workload pods | `oc get pods -n openshift-cnv -o wide` | Check pod status, restart counts, and node placement. Look for CrashLoopBackOff, ImagePullBackOff, Pending, Error, and ContainerCreating. Identify nodes where expected DaemonSet pods are missing. | Identify unhealthy or missing pods and determine whether the issue affects specific nodes or the entire cluster. |
| 4. Check DaemonSet scheduling and pod creation events | `oc get events -n openshift-cnv --sort-by=.lastTimestamp` | Look for FailedScheduling, insufficient CPU or memory, node affinity mismatches, untolerated taints, image pull failures, and container creation errors. | Resolve the underlying scheduling, resource, image availability, or configuration issue. |
| 5. Describe the failing pod | `oc describe pod <failing-pod-name> -n openshift-cnv` | Check pod conditions, container states, restart counts, scheduling failures, events, volume mounts, and readiness/liveness probe failures. | Identify the underlying reason for pod failure and address the reported issue. |
| 6. Check current container logs | `oc logs <failing-pod-name> -n openshift-cnv --all-containers` | Look for application errors, configuration issues, permission errors, failed network initialization, and other container-level failures. | Identify the root cause from the logs and resolve the corresponding configuration or application issue. |
| 7. Check previous container logs | `oc logs <failing-pod-name> -n openshift-cnv --all-containers --previous` | Look for errors from the previous container instance, especially when the container has restarted or is in CrashLoopBackOff. | Use previous logs to identify the reason for container termination. |
| 8. Describe the affected DaemonSet | `oc describe daemonset <daemonset-name> -n openshift-cnv` | Check desired, current, updated, and available replicas. Review events, scheduling restrictions, and rollout conditions. | Identify why the DaemonSet cannot create or make its expected pods ready. |
| 9. Check the parent HyperConverged CR | `oc get hyperconverged kubevirt-hyperconverged -n openshift-cnv -o jsonpath='{range .status.conditions[*]}{.type}{"\t"}{.status}{"\t"}{.message}{"\n"}{end}'` | Look for degraded conditions, reconciliation errors, and messages indicating that networking configuration is being managed or reverted by the HyperConverged operator. | If CNAO configuration changes keep reverting, investigate the parent HyperConverged CR. Apply supported configuration changes through the parent resource rather than directly modifying operator-managed resources. |

---

## Mitigation

1. Identify the unhealthy networking component using the NetworkAddonsConfig status conditions.
2. Check the affected DaemonSet and compare desired, current, and ready pod counts.
3. Identify missing or unhealthy pods and the nodes where they should be scheduled.
4. Investigate pod events, container logs, node health, resource availability, image availability, and scheduling constraints.
5. If CNAO configuration changes keep reverting, investigate the parent HyperConverged CR and make changes through the supported configuration interface.
6. Allow the operator to reconcile the resources after resolving the underlying issue.
7. Verify that the NetworkAddonsConfig resource and affected networking components return to a healthy state.

## Related Alerts

- HCOOperatorConditionsUnhealthy
- KubeDaemonSetNotScheduled




