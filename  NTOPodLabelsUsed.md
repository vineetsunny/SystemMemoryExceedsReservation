# NTOPodLabelsUsed

PrometheusRule Source: `node-tuning-operator` · Alert Severity: `Warning` · Pending Period: `30m` 

---

## Meaning

The alert indicates that the Node Tuning Operator is currently using pod-label-based matching in one or more custom Tuned Custom Resources (CRs).

***Expression***

```bash
nto_pod_labels_used_info == 1
```
The alert is triggered when the metric returns a value of 1 continuously for 30 minutes.


`Note:`
The Node Tuning Operator is using deprecated functionality. Using pod label matching has been discouraged since OCP 4.4 and this functionality will be removed in future versions. Please revise and adjust your configuration (Tuned custom resources).

--- 

## Impact 

-  Pod-label matching is deprecated and may be removed in future OpenShift releases, potentially affecting existing custom Tuned configurations.

- Unexpected TuneD profile selection may result in incorrect node-level tuning and impact workload performance.

- Pod movement between nodes can influence profile matching, potentially changing the tuning applied to nodes.

- Pod-label-based matching introduces additional configuration complexity, particularly in large-scale clusters.

- Managing multiple custom Tuned CRs with pod-label matching can make profile selection and troubleshooting more complicated.

- Existing custom tuning configurations may require modification before future OpenShift upgrades to avoid compatibility issues.

- No immediate cluster outage, node failure, or application downtime is expected solely due to this alert.

Overall Impact: This is primarily a configuration deprecation and future compatibility concern. It does not indicate an immediate production outage but requires proactive remediation.

---

## Diagnosis

Steps to analyze the issue, identify the affected Tuned resources and workloads.

| Step | Command | Expected Result |
|---|---|---|
| List all Tuned custom resources. | `oc get tuned -n openshift-cluster-node-tuning-operator` | Lists all `Tuned` CRs and their `VALID` status (ignore `default`). |
| Identify pod-label-based matching. | `oc get tuned -n openshift-cluster-node-tuning-operator -o yaml` | Identifies custom `Tuned` CRs containing `type: pod` under `spec.recommend.match`. |
| Identify workloads using the pod label. | `oc get pods -A -l <label-key>=<label-value> -o wide` | Lists matching pods, namespaces, and the worker nodes hosting them. |
| Verify applied TuneD profiles. | `oc get profiles.tuned.openshift.io -n openshift-cluster-node-tuning-operator` | Displays the applied TuneD profile per node along with `APPLIED` and `DEGRADED` status. |
| Check Node Tuning Operator health. | `oc get co node-tuning` | Verifies `AVAILABLE=True`, `PROGRESSING=False`, and `DEGRADED=False`. |
| Review Node Tuning Operator logs. | `oc logs -n openshift-cluster-node-tuning-operator -l name=cluster-node-tuning-operator --since=1h` | Helps identify operator reconciliation, profile matching, or configuration-related issues. |

---

## Mitigation

****1. Back Up Affected Custom `Tuned` CRs****

```bash
oc get tuned <custom-tuned-name> -n openshift-cluster-node-tuning-operator -o yaml > backup-<custom-tuned-name>.yaml
```

****2. Label Target Nodes and Pin Workloads (Skip if targeting a whole MachineConfigPool)****

```bash
oc label node <node-name> <node-label-key>=<node-label-value>
```

Once `type: pod` is removed in the next step, the Node Tuning Operator stops watching pod labels and selects nodes using node labels instead. Labeling the target nodes ensures they retain the custom TuneD profile, while adding a matching nodeSelector to the workload guarantees pods stay scheduled onto those tuned nodes.

****3. Replace `type: pod` in the Custom Tuned CR****

Replace type: pod with either node-label matching (type: node) or MachineConfigPool matching (machineConfigLabels):

```bash
oc edit tuned <custom-tuned-name> -n openshift-cluster-node-tuning-operator
```
For details on how to structure the manifest, refer to the official documentation - [Custom tuning specification](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/scalability_and_performance/using-node-tuning-operator#custom-tuning-specification_node-tuning-operator)

****4. Verify Tuned CR Validation Status****

```bash
oc get tuned -n openshift-cluster-node-tuning-operator 
```
Confirm VALID is `True` and type: pod is removed.

****5. Verify Profile Application and Operator Health****

```bash
oc get profiles.tuned.openshift.io -n openshift-cluster-node-tuning-operator
oc get co node-tuning
```

Target nodes show <custom-profile-name> with APPLIED=True and DEGRADED=False, and co/node-tuning reports AVAILABLE=True, PROGRESSING=False, and DEGRADED=False.

****6. Confirm Metric Reset and Alert Resolution****

Verify in OpenShift Monitoring (Observe → Metrics and Observe → Alerting) that the pod-label metric has reset to 0 and the alert has cleared:
```bash
nto_pod_labels_used_info == 0
```