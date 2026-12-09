# NTOInvalidTunedExist

PrometheusRule Source: `node-tuning-operator` · Alert Severity: `Warning` · Pending Period: `30m` 

---          

## Meaning

The NTOInvalidTunedExist alert is triggered when one or more custom Tuned resources in the openshift-cluster-node-tuning-operator namespace fail the Node Tuning Operator (NTO) internal validation checks.

***Expression***

```bash
nto_invalid_tuned_exist_info == 1
```

The metric nto_invalid_tuned_exist_info becomes 1 when an invalid custom Tuned resource is detected, and alert fires when the condition remains true continuously for 30 minutes.

---

## Impact

An invalid custom Tuned resource can prevent the Node Tuning Operator from correctly processing the intended custom tuning configuration.Potential impacts include:

- Invalid profiles may not be processed or applied as expected.
- Multiple custom resources defining the same profile name with different configurations can cause ambiguity.
- Nodes may continue using previously applied tuning configurations instead of the intended custom configuration.
- The operator reports validation errors, requiring administrator intervention to identify and correct the invalid resource.

---

## Diagnosis 

| Command |  What to Check |
| --- | --- |
| **List custom Tuned resources** – `oc get tuned -n openshift-cluster-node-tuning-operator` | Identify all custom Tuned resources in the namespace. |
| **Verify resource validation status** – `oc get tuned -n openshift-cluster-node-tuning-operator` | Check the `VALID` column. A value of `False` indicates that the resource failed validation. |
| **Check resource details** – `oc describe tuned <tuned-resource-name> -n openshift-cluster-node-tuning-operator` | Review the resource specification and look for duplicate or conflicting profile definitions. |
| **Inspect profile definitions** – `oc get tuned <tuned-resource-name> -n openshift-cluster-node-tuning-operator -o yaml` | Check `spec.profile` for duplicate profile names and conflicting content. Also review the `spec.recommend` section. |
| **Check operator logs** – `oc logs -n openshift-cluster-node-tuning-operator -l name=cluster-node-tuning-operator --since=1h` | Look for validation errors, duplicate profiles, invalid configurations, or other failures. |
| **Filter relevant errors** – `oc logs -n openshift-cluster-node-tuning-operator -l name=cluster-node-tuning-operator --since=1h \| grep -iE "invalid\|duplicate\|error\|failed"` | Identify the exact resource and profile causing the validation failure. |
| **Inspect the affected resource** – `oc get tuned <tuned-resource-name> -n openshift-cluster-node-tuning-operator -o yaml` | Confirm the invalid profile definition before proceeding with remediation. |

---

## Mitigation

1. Identify the Tuned resource reporting `VALID=False`.

2.  Check spec.profile for duplicate profile names or conflicting profile definitions.

3. Remove duplicate entries or rename conflicting profiles to ensure each profile has a unique name.

4. Verify resource status: Run the following command and confirm VALID=True:

   ```bash
   oc get tuned -n openshift-cluster-node-tuning-operator
   ```

5. Confirm alert resolution: Verify that `nto_invalid_tuned_exist_info returns` to 0 and the NTOInvalidTunedExist alert transitions to resolved.
