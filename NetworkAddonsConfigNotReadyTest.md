## Reproduce NetworkAddonsConfigNotReady Alert Procedure

The alert fires when the Cluster Network Addons Operator (CNAO) reports that OpenShift Virtualization's additional network components (Multus, Linux Bridge, KubeMacPool, IPAM, or Passt) are not ready (kubevirt_cnao_cr_ready == 0), or when Prometheus loses visibility into CNAO's metrics (absent(kubevirt_cnao_cr_ready)).

In this test, Blocking new bridge-marker pod creation via a ValidatingWebhookConfiguration and deleting one pod, pinning the DaemonSet at 3/4 READY replicas.

cluster-network-addons-operator (CNAO) requires numberReady == desiredNumberScheduled for all managed DaemonSets. With bridge-marker at 3/4, CNAO marks NetworkAddonsConfig as Available: False (Progressing: True), dropping the kubevirt_cnao_cr_ready metric from 1 to 0 for over 5 minutes.

---

***1. Create a temporary webhook that blocks only new bridge-marker pods:***

```bash
cat <<EOF | oc apply -f -
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: test-block-bridge-marker
webhooks:
- name: block-bridge-marker.example.com
  admissionReviewVersions: ["v1"]
  sideEffects: None
  failurePolicy: Fail
  clientConfig:
    url: "https://127.0.0.1:443/block"
  namespaceSelector:
    matchLabels:
      kubernetes.io/metadata.name: openshift-cnv
  objectSelector:
    matchLabels:
      name: bridge-marker
  rules:
  - apiGroups: [""]
    apiVersions: ["v1"]
    operations: ["CREATE"]
    resources: ["pods"]
EOF
```

***2. Delete one bridge-marker pod:***

```bash
oc delete pod -n openshift-cnv $(oc get pods -n openshift-cnv -l name=bridge-marker -o jsonpath='{.items[0].metadata.name}')
```


***3.Verify NetworkAddonsConfig flips to Available: False***

```bash
oc get networkaddonsconfig cluster -o jsonpath='{.status.conditions}' | jq . 
```

Sample output:

```bash
% oc get networkaddonsconfig cluster -o jsonpath='{.status.conditions}' | jq .                                                                  
[
  {
    "lastTransitionTime": "2026-11-30T00:27:59Z",
    "message": "DaemonSet \"openshift-cnv/bridge-marker\" is not available (awaiting 1 nodes)",
    "reason": "Deploying",
    "status": "True",
    "type": "Progressing"
  },
  {
    "lastTransitionTime": "2026-11-30T00:07:12Z",
    "status": "False",
    "type": "Degraded"
  },
  {
    "lastTransitionTime": "2026-11-30T00:27:59Z",
    "message": "Configuration is in process",
    "reason": "Startup",
    "status": "False",
    "type": "Available"
  }
]

```

***4. Verify the alert in openshift prometheus console: Observe > Alerting***

---

## Cleanup:

***1. Delete the webhook***

```bash
oc delete validatingwebhookconfiguration test-block-bridge-marker
```

***2. Verify NetworkAddonsConfig flips to Available: True***

```bash
oc get networkaddonsconfig cluster -o jsonpath='{.status.conditions}' | jq .
```

Sample output:

```bash
oc get networkaddonsconfig cluster -o jsonpath='{.status.conditions}' | jq .
[
  {
    "lastTransitionTime": "2026-11-30T00:38:54Z",
    "status": "False",
    "type": "Progressing"
  },
  {
    "lastTransitionTime": "2026-11-30T00:07:12Z",
    "status": "False",
    "type": "Degraded"
  },
  {
    "lastTransitionTime": "2026-11-30T00:38:54Z",
    "status": "True",
    "type": "Available"
  }
]

```

***3. Alert should be resolved***