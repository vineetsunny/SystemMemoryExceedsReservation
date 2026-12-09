
## Reproduce NTOInvalidTunedExist Alert
 
The NTOInvalidTunedExist alert fires whenever at least one custom Tuned resource in the `openshift-cluster-node-tuning-operator` namespace fails the operator's internal validation checks and remains unfixed for 30 minutes.
 
---

### 1. Apply the duplicate-profile Tuned manifest

Defining two entries in spec.profile with the exact same name

```bash
cat <<EOF | oc apply -f -
apiVersion: tuned.openshift.io/v1
kind: Tuned
metadata:
  name: invalid-tuned-test
  namespace: openshift-cluster-node-tuning-operator
spec:
  profile:
  - name: dup-profile
    data: |
      [main]
      summary=Duplicate profile test
  - name: dup-profile
    data: |
      [main]
      summary=Duplicate profile test 2
  recommend:
  - priority: 20
    profile: dup-profile
EOF
```

---OR

***Other method to generate the alert by applying two separate Tuned CRs defining the same profile name.***

```bash
cat <<EOF | oc apply -f -
apiVersion: tuned.openshift.io/v1
kind: Tuned
metadata:
  name: custom-tuned-a
  namespace: openshift-cluster-node-tuning-operator
spec:
  profile:
  - name: high-throughput
    data: |
      [main]
      summary=Profile from team A
      [sysctl]
      vm.swappiness=10
  recommend:
  - priority: 20
    profile: high-throughput
EOF
---
cat <<EOF | oc apply -f -
apiVersion: tuned.openshift.io/v1
kind: Tuned
metadata:
  name: custom-tuned-b
  namespace: openshift-cluster-node-tuning-operator
spec:
  profile:
  - name: high-throughput
    data: |
      [main]
      summary=Profile from team B
      [sysctl]
      vm.swappiness=20
  recommend:
  - priority: 20
    profile: high-throughput
EOF
```

### 2. Check logs:

```bash
oc logs -n openshift-cluster-node-tuning-operator -l name=cluster-node-tuning-operator | grep -iE "invalid|duplicate|error|failed"
```
Sample example:

```bash
E1206 11:46:20.707717       1 validator.go:58] duplicate TuneD profile dup-profile with conflicting content detected in tuned/invalid-tuned-test.
E1206 11:46:20.728215       1 validator.go:58] duplicate TuneD profile dup-profile with conflicting content detected in tuned/invalid-tuned-test.
```

### 3. Check the status:

```bash
oc get tuned -n openshift-cluster-node-tuning-operator
```

VALID status would be `False`


## Cleanup:

```bash
oc delete tuned invalid-tuned-test -n openshift-cluster-node-tuning-operator
```