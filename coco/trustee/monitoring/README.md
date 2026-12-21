# Monitoring Trustee (KBS) with OpenShift

KBS serves Prometheus metrics at `/metrics` on its API port (8080), unauthenticated and always on. These manifests scrape it with OpenShift user workload monitoring and alert on the security-relevant counters.

The PodMonitor was tested on OCP 4.22.18 with the Red Hat build of Trustee, KBS deployed from a `TrusteeConfig` with `profileType: Permissive`. Three of the four alerts were fired on that cluster with the tests below; `KbsResourcePolicyViolations` needs a confidential VM and has not been fired yet.

## Files

| File | What it does |
|---|---|
| `podmonitor.yaml` | Tells the user workload Prometheus to scrape the KBS pods (`app: kbs`, port `kbs`) |
| `prometheusrule.yaml` | Four alerts: KBS down, attestation failures, resource policy violations, auth errors |

## Metrics

| Area | Metrics |
|---|---|
| Auth handshake | `kbs_auth_requests_total`, `kbs_auth_successes_total`, `kbs_auth_errors_total` |
| Attestation | `kbs_attestation_requests_total`, `kbs_attestation_successes_total`\*, `kbs_attestation_failures_total`\*, `kbs_attestation_errors_total` |
| Resource policy | `kbs_policy_evaluations_total`, `kbs_policy_approvals_total`, `kbs_policy_violations_total`, `kbs_policy_errors_total` |
| Secrets | `kbs_resource_reads_total`\*, `kbs_resource_writes_total`\*, `kbs_resource_deletes_total`\* |
| HTTP | `kbs_http_requests_total`, `kbs_http_request_duration_seconds`, `kbs_http_request_size_bytes`, `kbs_http_response_size_bytes`, `kbs_http_active_connections` |
| Build | `kbs_build_info` |

\* Labelled (`tee_type` or `resource_path`): the series only appears after its first event, so a query on it returns nothing on a quiet cluster.

The HTTP latency and size metrics are histograms, queried with a `_bucket`, `_sum` or `_count` suffix.

## Steps

1. Check the namespace is not claimed by platform monitoring. User workload monitoring skips any namespace labelled `openshift.io/cluster-monitoring=true`, so the label must be absent:
   ```bash
   oc get ns trustee-operator-system --show-labels | grep -o 'openshift.io/cluster-monitoring=[a-z]*'
   ```
   - **No output:** the label is not set. This is the expected result; go to step 2. It does not depend on user workload monitoring being on yet.
   - **`openshift.io/cluster-monitoring=true`:** the namespace belongs to platform monitoring, and user workload monitoring will not scrape it. Remove the label, then go to step 2:
     ```bash
     oc label ns trustee-operator-system openshift.io/cluster-monitoring-
     ```
     To keep the label instead, skip user workload monitoring: the platform Prometheus picks up the PodMonitor, but needs a Role and RoleBinding that let `prometheus-k8s` in `openshift-monitoring` get, list and watch pods in `trustee-operator-system`.
   - **`openshift.io/cluster-monitoring=false`:** same as no output; go to step 2.

2. Turn on user workload monitoring, once per cluster. If `cluster-monitoring-config` already exists, add `enableUserWorkload: true` to its `config.yaml` instead:
   ```bash
   oc create configmap cluster-monitoring-config -n openshift-monitoring \
     --from-literal=config.yaml='enableUserWorkload: true'
   oc -n openshift-user-workload-monitoring get pods   # wait for prometheus-user-workload-* Running
   ```

3. Apply the manifests. Apply both together: the alert rules only see metrics the PodMonitor collects, so a PrometheusRule on its own applies cleanly but never fires.
   ```bash
   oc apply -f podmonitor.yaml -f prometheusrule.yaml
   oc get podmonitor,prometheusrule -n trustee-operator-system
   ```

4. Check, in the console:
   - **Observe → Targets**, filter on `trustee-operator-system`: the `kbs` target shows Up.
   - **Observe → Metrics**: `kbs_auth_requests_total` returns a value. To see every KBS metric at once, without the histogram buckets:
     ```
     {__name__=~"kbs_.+", __name__!~".+_bucket"}
     ```
   - **Observe → Alerting → Alerting rules**, filter on Source **User** and search `kbs`: the four rules are listed as **Inactive**, which means they loaded and nothing is wrong right now.

   If the rules do not appear within a minute or two, the PrometheusRule was probably rejected. A PromQL error shows up in the operator that loads user rules, not as an `oc apply` error:
   ```bash
   oc logs -n openshift-user-workload-monitoring deploy/prometheus-operator | grep -i -A2 kbs
   ```

5. Make the alerts reach someone. Until a receiver is configured, alerts only show in the console. Add one under **Administration → Cluster Settings → Configuration → Alertmanager → Create Receiver** (email, Slack, PagerDuty or webhook), routing on the `severity` label: `critical` for `KbsDown`, `warning` for the rest.

`KbsDown` matches the scrape job by name, `job="trustee-operator-system/kbs"` (PodMonitor namespace/name). If you rename or move the PodMonitor, update the rule too, or `KbsDown` fires permanently.

## Test the alerts

Three of the four alerts can be fired without a confidential VM. Run these from a machine logged in to the cluster:

```bash
NS=trustee-operator-system
oc -n $NS port-forward svc/kbs-service 8080:8080 >/dev/null &
```

| Alert | Fires without a CVM? | How |
|---|---|---|
| `KbsAuthErrors` | Yes | Handshake with an old protocol version |
| `KbsDown` | Yes | Scale KBS to zero for more than 5 minutes |
| `KbsAttestationFailures` | Yes | Send evidence KBS cannot verify |
| `KbsResourcePolicyViolations` | No | Needs an attested CVM asking for a secret the policy refuses |

> **Seeing the alerts in the console:** **Observe → Alerting → Alerts** opens with a **Source: Platform** filter, which hides every user workload alert, the KBS alerts included. Clear that filter (or select Source **User**) and search `kbs` to see them Pending and then Firing.

### 1. KbsAuthErrors

A request with an old protocol version is rejected and counts as an auth error:

```bash
curl -s -X POST localhost:8080/kbs/v0/auth -H 'content-type: application/json' \
  -d '{"version":"0.0.1","tee":"snp","extra-params":""}'
curl -s localhost:8080/metrics | grep '^kbs_auth_errors_total'
```

Expected:
- The request gets an error response and `kbs_auth_errors_total` goes up by 1.
- Within a scrape interval or two the alert shows **Firing**. It has no `for:`, so it skips Pending.
- It clears about 10 minutes after the last error.

### 2. KbsDown

Scale KBS to zero through its KbsConfig. The KbsConfig is named after the TrusteeConfig (`<trusteeconfig-name>-kbs-config`), and the operator keeps the replica count you set there:

```bash
KBSCONFIG=$(oc get kbsconfig -n $NS -o name)
oc patch $KBSCONFIG -n $NS --type merge -p '{"spec":{"KbsDeploymentSpec":{"replicas":0}}}'
```

Expected:
- **Pending** about a minute after the pod goes, then **Firing** after 5 minutes.
- The port-forward breaks while KBS is down.

This is the test to use to check an alert reaches your receiver, not just the console.

Once you have seen it fire, scale KBS back up:

```bash
oc patch $KBSCONFIG -n $NS --type merge -p '{"spec":{"KbsDeploymentSpec":{"replicas":1}}}'
oc -n $NS rollout status deploy/trustee-deployment
oc -n $NS port-forward svc/kbs-service 8080:8080 >/dev/null &
```

The alert clears once the pod is back and scraped. The last command restarts the port-forward for the next test.

### 3. KbsAttestationFailures

Start a real handshake to get a nonce and a session cookie, then send an attestation whose evidence is junk. The verifier rejects it, and that rejection is what the failures counter counts:

```bash
NONCE=$(curl -s -c jar -X POST localhost:8080/kbs/v0/auth -H 'content-type: application/json' \
  -d '{"version":"0.4.0","tee":"snp","extra-params":""}' | sed -n 's/.*"nonce":"\([^"]*\)".*/\1/p')
curl -s -b jar -X POST localhost:8080/kbs/v0/attest -H 'content-type: application/json' -d '{
  "runtime-data": {"nonce": "'"$NONCE"'",
    "tee-pubkey": {"kty":"EC","crv":"P-256","alg":"ES256","x":"AA","y":"AA"}},
  "tee-evidence": {"primary_evidence": {"not":"a real report"}, "additional_evidence": ""}}'
curl -s localhost:8080/metrics | grep -E '^kbs_attestation_(failures|errors)_total'
rm -f jar
```

Expected:
- `kbs_attestation_failures_total{tee_type="snp"}` appears with value 1. The series did not exist before, so this also exercises the rule's "first failure" clause.
- The alert shows **Firing** within a couple of minutes and clears about 10 minutes later.
- If only `kbs_attestation_errors_total` goes up, the request never reached the verifier (your KBS expects a different request shape), and the alert rightly stays quiet.

### 4. KbsResourcePolicyViolations

This counter only moves after a valid attestation token is checked against the resource policy, and a valid token needs real SEV-SNP evidence. Test it from a confidential VM that requests a secret the policy refuses. With the Permissive profile the policy allows everything, so use a Restricted profile or a custom resource policy for this test.

## Caveats

- `/metrics` needs no authentication, and the `resource_path` label reveals which secrets exist and how often they are read. The operator's `kbs-allow-ingress` NetworkPolicy allows port 8080 from any client; if you narrow it, keep `openshift-user-workload-monitoring` allowed.
- The metrics carry no caller identity. They show that a secret was read, not which workload read it.
