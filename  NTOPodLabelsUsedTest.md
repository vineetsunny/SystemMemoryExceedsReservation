## Reproduce `NTOPodLabelsUsed` Alert

This test validates the detection and resolution workflow for the **`NTOPodLabelsUsed`** alert (`nto_pod_labels_used_info == 1`) in a non-production OpenShift cluster. It creates a minimal custom `Tuned` Custom Resource (CR) using deprecated pod-label matching (`type: pod`), verifies that the CR is accepted and the Prometheus metric/alert triggers.

## Procedure

### 1. Create a temporary Custom `Tuned` CR with Pod-Label Matching

Apply a minimal Tuned resource in the openshift-cluster-node-tuning-operator namespace that defines a match rule with `type: pod`

```bash
oc apply -f - <<EOF
apiVersion: tuned.openshift.io/v1
kind: Tuned
metadata:
  name: reproduce-pod-label-alert
  namespace: openshift-cluster-node-tuning-operator
spec:
  profile:
  - name: reproduce-pod-label-profile
    data: |
      [main]
      summary=Reproduce NTOPodLabelsUsed alert
      include=openshift-node
  recommend:
  - profile: reproduce-pod-label-profile
    priority: 25
    match:
    - label: node-role.kubernetes.io/worker
      match:
      - label: test-nto-pod-label
        value: "true"
        type: pod
EOF
```

### 2. Verify Tuned CR Validation Status

```bash
oc get tuned -n openshift-cluster-node-tuning-operator                                                
NAME                        VALID   AGE
default                     True    2d1h
reproduce-pod-label-alert   False   3m13s
```
`VALID` status appear as `False`

### 3.  Verify the alert (Observe → Alerting)

---

## Cleanup 

Delete the custom tuned resource.

```bash
oc delete tuned reproduce-pod-label-alert -n openshift-cluster-node-tuning-operator --ignore-not-found
```