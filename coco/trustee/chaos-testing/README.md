# Trustee HA and chaos testing runbook

Last updated: December 2026

This runbook tests two things on the Red Hat build of Trustee: whether KBS stays available with more than one replica, and whether it fails closed when parts of it break. Every test is marked **No CVM** (run it now, on the current cluster) or **CVM** (needs a confidential VM on AMD SEV-SNP hardware).

- [Scope and test environment](#scope-and-test-environment)
  - [Known environment issues](#known-environment-issues)
- [Before you start](#before-you-start)
- [Test 1: high availability with two KBS replicas](#test-1-high-availability-with-two-kbs-replicas)
  - [1.1 Scale to two replicas (No CVM)](#11-scale-to-two-replicas-no-cvm)
  - [1.2 Show that sessions live in one pod (No CVM)](#12-show-that-sessions-live-in-one-pod-no-cvm)
  - [1.3 Through the service, without session affinity (No CVM)](#13-through-the-service-without-session-affinity-no-cvm)
  - [1.3b Through the service, one connection per exchange (No CVM)](#13b-through-the-service-one-connection-per-exchange-no-cvm)
  - [1.4 Turn on session affinity and repeat (No CVM)](#14-turn-on-session-affinity-and-repeat-no-cvm)
  - [1.5 Fail over one replica under load (No CVM)](#15-fail-over-one-replica-under-load-no-cvm)
  - [1.6 Check monitoring with two replicas (No CVM)](#16-check-monitoring-with-two-replicas-no-cvm)
  - [1.7 Attest through two replicas (CVM)](#17-attest-through-two-replicas-cvm)
  - [1.8 Clean up](#18-clean-up)
- [Test 2a: chaos tests without a CVM](#test-2a-chaos-tests-without-a-cvm)
  - [N1: delete the KBS pod mid-handshake](#n1-delete-the-kbs-pod-mid-handshake)
  - [N1b: restart only the KBS container mid-handshake](#n1b-restart-only-the-kbs-container-mid-handshake)
  - [N2: delete a generated ConfigMap](#n2-delete-a-generated-configmap)
  - [N3: delete the generated auth secret](#n3-delete-the-generated-auth-secret)
  - [N4: delete the KbsConfig](#n4-delete-the-kbsconfig)
  - [N5: delete the operator pod](#n5-delete-the-operator-pod)
  - [N6: scale KBS to zero and wait for the page](#n6-scale-kbs-to-zero-and-wait-for-the-page)
  - [N7: drain the node running KBS](#n7-drain-the-node-running-kbs)
  - [N8: protocol version mismatch](#n8-protocol-version-mismatch)
  - [N9: handshake flood](#n9-handshake-flood)
  - [N10: malformed and oversized requests](#n10-malformed-and-oversized-requests)
- [Test 2b: chaos tests that need a CVM](#test-2b-chaos-tests-that-need-a-cvm)
  - [Hardware and setup needed](#hardware-and-setup-needed)
  - [C1: baseline](#c1-baseline)
  - [C2: KBS down while the pod starts](#c2-kbs-down-while-the-pod-starts)
  - [C3: KBS restarted mid-attestation](#c3-kbs-restarted-mid-attestation)
  - [C4: KBS restarted while the pod holds a token](#c4-kbs-restarted-while-the-pod-holds-a-token)
  - [C5: VCEK missing or for the wrong firmware](#c5-vcek-missing-or-for-the-wrong-firmware)
  - [C6: reference values do not match](#c6-reference-values-do-not-match)
  - [C7: resource policy denies the secret](#c7-resource-policy-denies-the-secret)
  - [C8: network blocked between the pod and KBS](#c8-network-blocked-between-the-pod-and-kbs)
- [Results log](#results-log)
- [Sources](#sources)

## Scope and test environment

Our latest test ran on Red Hat build of Trustee 1.3.0 (operator trustee-operator.v1.3.0, upgraded from 1.2.1). Both features this runbook relies on arrived in Red Hat build of Trustee 1.0: the `TrusteeConfig` resource, and Prometheus metrics on KBS ([Trustee 1.0 announcement](https://www.redhat.com/de/blog/red-hat-openshift-sandboxed-containers-111-and-red-hat-build-trustee-10-accelerate-confidential-computing-across-hybrid-cloud)). Re-check the version before each test run, since an upgrade can change the expected results:

```bash
oc get csv -n trustee-operator-system | grep -i trustee
curl -s localhost:8080/metrics | grep kbs_build_info   # needs a port-forward; only build_date is useful
```

| Item | Value |
| --- | --- |
| OpenShift | 4.22.18, agent-based install, 3 control-plane and 3 worker nodes; libvirt VMs on one Dell R640 shared with 6 other VMs |
| OpenShift sandboxed containers | 1.13.1 |
| Trustee operator | 1.3.0 (`trustee-operator.v1.3.0`, replaces 1.2.1) |
| KBS image | `registry.redhat.io/build-of-trustee/trustee-rhel9@sha256:85312d29d6ea…`, KBS built 2026-12-07 |
| KBS deployment | `TrusteeConfig` named `trusteeconfig`, `profileType: Permissive`, one replica |
| Generated objects | KbsConfig `trusteeconfig-kbs-config`, Deployment `trustee-deployment`, Service `kbs-service` on 8080 |
| Monitoring | PodMonitor `kbs` and PrometheusRule `kbs` from `coco/trustee/monitoring` in the repo |
| SEV-SNP hardware | none, so CVM tests are blocked |

Identify the KBS release by the operator version and image digest, not by `kbs_build_info`. Its `version` label is always `0.1.0`, a placeholder in the source tree, and the Red Hat build reports `git_hash="unknown"`; only `build_date` changes between builds.

The expected results below come from reading the upstream trustee and trustee-operator source (December 2026). The Red Hat build may differ, so treat each expected result as a hypothesis the test confirms or refutes.

### Known environment issues

The lab cluster has two problems of its own. Neither is a Trustee problem, but both affect what some tests show.

- **Control-plane stalls, most likely from CPU overcommit (not yet confirmed).** The R640 has 64 hardware threads and its VMs have 158 vCPUs, about 2.5 times as many. When other VMs get busy, the etcd leader’s VM waits for CPU, etcd holds a leader election (`increase(etcd_server_leader_changes_seen_total[1d])` read 8.19 on 2026-12-21; a healthy cluster is near 0), and API requests stall for seconds. Every controller that uses leader election then loses its lease and restarts: the Trustee operator 448 times in 6 days 18 hours, kube-controller-manager about 800 times per master in 37 days, the Service Mesh operator 227 times in 3.4 days. The operator log ends with `Failed to renew lease … context deadline exceeded` and `leader election lost`; etcd on master1 shows `waiting for ReadIndex response took too long` and `lost leader` with no `slow fdatasync`, so the disk is not the cause. CPU steal on master2 was 0 in a 30-second vmstat sample, which neither confirms nor rules out stalls of a second or two every 20–40 minutes; confirm with steal from Prometheus or CPU pressure (/proc/pressure/cpu) on the host at the time of a stall, and if both stay flat, suspect the libvirt bridge between the masters. KBS keeps serving through it (1.5). Before N2–N5, check the operator has not just restarted, and rerun once if a result looks odd. Fix on the host: stop unused VMs, or give the master VMs CPU priority or pinned cores.
- **No time sync.** chrony on the masters reaches none of its public NTP sources (stratum 0, reach 0), so `NodeClockNotSynchronising` fires. Point chrony at a source the VMs can reach, such as the R640 or the bastion.

## Before you start

Run these once per session so every test starts from a known-good baseline.

1. Set shell variables used by every test:

   ```bash
   NS=trustee-operator-system
   KC=trusteeconfig-kbs-config
   ```
2. Check KBS is healthy and note the pod, node and restart count:

   ```bash
   oc get trusteeconfig,kbsconfig -n $NS
   oc get pod -n $NS -l app=kbs -o wide
   ```
3. Start a test client pod inside the cluster. Requests through `kbs-service` must come from inside the cluster: `oc port-forward svc/...` always pins to a single pod, so it cannot show load balancing.

   ```bash
   oc run kbs-client -n $NS --image=registry.access.redhat.com/ubi9/ubi --restart=Never -- sleep infinity
   oc wait -n $NS --for=condition=Ready pod/kbs-client
   ```

   The operator's NetworkPolicy `kbs-allow-ingress` lets any client reach port 8080, so this pod can reach KBS.
4. Save the auth request used throughout. It starts a KBS handshake (step 2 of the attestation flow) and gets a nonce and a session cookie back, without needing a CVM:

   ```bash
   AUTH='{"version":"0.4.0","tee":"snp","extra-params":""}'
   oc exec -n $NS kbs-client -- curl -s -X POST http://kbs-service:8080/kbs/v0/auth \
     -H 'content-type: application/json' -d "$AUTH"
   ```

   Expected: `{"nonce":"...","extra-params":""}`.
5. Open **Observe → Targets** and **Observe → Alerting** in the console. Every test records whether `KbsDown`, `KbsAuthErrors`, `KbsAttestationFailures` or `KbsResourcePolicyViolations` fired.

Run the tests only on a lab cluster. Several of them take KBS down, and while KBS is down no confidential pod that needs a secret can start.

## Test 1: high availability with two KBS replicas

Two replicas only give real HA once client sessions stick to one pod. KBS stores each handshake’s session in the pod that started it: the generated config uses the `LocalFs` storage backend on an in-memory `emptyDir` volume that belongs to that pod. So a session survives a KBS container restart but not a pod delete, and no other replica can see it.

How often that matters depends on the client. `kbs-service` balances per TCP connection, not per request, and the guest’s KBS client reuses one connection for auth, attest and resource requests, so most real attestations stay on one pod (1.3b). A new connection mid-attestation can still split them: after KBS’s idle timeout (about 5 seconds, the HTTP server default), a dropped connection or a retry. The guest re-handshakes after a 401 on a resource request, up to 3 times, but a split between auth and attest is returned as an error. So without sticky sessions or a shared session store, expect occasional failures rather than half.

Upstream KBS can also keep sessions in a shared Redis or Postgres store (`session_storage_type`), which would remove the need for sticky sessions. The operator always generates `LocalFs`, though, and `TrusteeConfig` has no field for it ([KBS storage config](https://github.com/confidential-containers/trustee/blob/main/kbs/docs/config.md); the [upstream sticky-sessions doc](https://github.com/confidential-containers/trustee-operator/blob/main/docs/sticky-sessions.md) still says sessions are held in memory). Steps 1–6 run without a CVM; step 7 needs one.

### 1.1 Scale to two replicas (No CVM)

1. Confirm the field name in your build. Upstream it is `KbsDeploymentSpec.replicas` on the KbsConfig, a field `TrusteeConfig` leaves alone:

   ```bash
   oc explain kbsconfig.spec --recursive | grep -i -A2 deploymentspec
   ```
2. Scale and wait:

   ```bash
   oc patch kbsconfig $KC -n $NS --type merge -p '{"spec":{"KbsDeploymentSpec":{"replicas":2}}}'
   oc rollout status deploy/trustee-deployment -n $NS
   oc get pod -n $NS -l app=kbs -o wide
   ```
3. Check it survives a reconcile: wait two minutes, then confirm `oc get deploy trustee-deployment -n $NS` still shows 2/2.

Expected: two `trustee-deployment` pods Running, and Observe → Targets shows two `kbs` targets Up.

Record which node each pod is on. Upstream sets no pod anti-affinity and no PodDisruptionBudget, so both replicas can land on one node, and losing that node takes both down. If they share a node, note it as a finding.

### 1.2 Show that sessions live in one pod (No CVM)

This proves the HA risk directly. Start a handshake on pod A, then use its session cookie on pod B.

```bash
A=$(oc get pod -n $NS -l app=kbs -o jsonpath='{.items[0].metadata.name}')
B=$(oc get pod -n $NS -l app=kbs -o jsonpath='{.items[1].metadata.name}')
oc port-forward -n $NS pod/$A 18080:8080 >/dev/null &
oc port-forward -n $NS pod/$B 18081:8080 >/dev/null &
sleep 2
echo "$AUTH"                                  # must print the auth request; if empty, set AUTH again (Before you start, step 4)
errs() { curl -s localhost:$1/metrics | grep '^kbs_attestation_errors_total'; }
errs 18080; errs 18081                       # note both values
rm -f jar
curl -s -c jar -X POST localhost:18080/kbs/v0/auth -H 'content-type: application/json' -d "$AUTH"
grep kbs-session-id jar                      # must show a cookie; if not, the handshake failed
curl -s -w ' %{http_code}\n' -b jar localhost:18081/kbs/v0/resource/default/attestation-status/status   # to pod B
curl -s -w ' %{http_code}\n' -b jar localhost:18080/kbs/v0/resource/default/attestation-status/status   # to pod A
errs 18080; errs 18081
kill %1 %2
```

Expected: the auth call returns a nonce. Both resource requests are refused with the same `TokenNotFound` body, because the session never attested. Only the counters tell them apart: pod B’s `kbs_attestation_errors_total` goes up by 1, because B has never seen that session (“session not found”). Pod A’s stays the same, because A found the session.

If the auth call returns `RCAR handshake Auth failed: deserialize Request`, `$AUTH` is empty in this shell, no session was created, and the run does not count.

### 1.3 Through the service, without session affinity (No CVM)

```bash
oc exec -n $NS kbs-client -- bash -c '
AUTH={\"version\":\"0.4.0\",\"tee\":\"snp\",\"extra-params\":\"\"}
for i in $(seq 1 20); do
  curl -s -c /tmp/j -X POST http://kbs-service:8080/kbs/v0/auth -H "content-type: application/json" -d "$AUTH" >/dev/null
  curl -s -b /tmp/j http://kbs-service:8080/kbs/v0/resource/default/attestation-status/status >/dev/null
done'
```

Read the per-pod error counters in Observe → Metrics just before the loop and again just after:

```
sum by (pod) (kbs_attestation_errors_total)
```

The difference per pod is the exact error count. `sum(increase(kbs_attestation_errors_total[5m]))` gives a quick total without a before reading, but it extrapolates over the window, so it shows a decimal such as 10.77.

Expected: roughly half of the 20 handshakes, about 10, show up as errors, spread across both pods. This is the worst case: each `curl` opens a new TCP connection, and the service places each connection on a pod independently. A CVM needs auth, attest and resource requests to reach the same pod, but a real guest reuses one connection, so it fails far less often (1.3b). A reading with no before value also counts earlier errors, such as the one from 1.2.

### 1.3b Through the service, one connection per exchange (No CVM)

The same loop, but each auth and resource request share one TCP connection, as the guest’s KBS client does. `--next` keeps the connection; the `grep` checks it was reused and the session cookie was sent.

```bash
oc exec -n $NS kbs-client -- bash -c '
AUTH={\"version\":\"0.4.0\",\"tee\":\"snp\",\"extra-params\":\"\"}
for i in $(seq 1 20); do
  curl -sv -o /dev/null -c /tmp/j -X POST http://kbs-service:8080/kbs/v0/auth -H "content-type: application/json" -d "$AUTH" \
    --next -sv -o /dev/null -b /tmp/j http://kbs-service:8080/kbs/v0/resource/default/attestation-status/status 2>&1 \
    | grep -cE "Re-using existing connection|> Cookie: kbs-session-id"
done'
```

Read `sum by (pod) (kbs_attestation_errors_total)` before and after. Every line must print `2`; a `0` or `1` means the connection was not reused or no cookie was sent, and that iteration proves nothing.

Expected: neither pod’s count changes, with no session affinity. That shows per-connection balancing keeps one exchange on one pod; the risk left is a new connection opened mid-attestation.

### 1.4 Turn on session affinity and repeat (No CVM)

```bash
oc patch svc kbs-service -n $NS -p '{"spec":{"sessionAffinity":"ClientIP"}}'
```

Re-run the loop from 1.3, reading `sum by (pod) (kbs_attestation_errors_total)` before and after.

Expected: neither pod’s count changes, so no new errors. Then wait two minutes and check the operator has not reverted the change:

```bash
oc get svc kbs-service -n $NS -o jsonpath='{.spec.sessionAffinity}{"\n"}'
```

If it reads `None` again, the operator owns that field and affinity has to be requested from Red Hat or set another way. Record it as a finding.

`ClientIP` works inside the cluster because each confidential pod has its own IP. A client coming through an OpenShift Route needs the router to keep it on one pod instead: router cookies, or source balancing for passthrough routes. Test that separately if remote clusters use KBS.

### 1.5 Fail over one replica under load (No CVM)

1. In one terminal, send one handshake a second and print the status code:

   ```bash
   oc exec -n $NS kbs-client -- bash -c 'while true; do
     curl -s -o /dev/null -w "%{http_code} " -X POST http://kbs-service:8080/kbs/v0/auth \
       -H "content-type: application/json" -d "{\"version\":\"0.4.0\",\"tee\":\"snp\",\"extra-params\":\"\"}"
     sleep 1; done'
   ```
2. In a second terminal, delete one KBS pod: `oc delete pod -n $NS $A`.
3. Watch for 2 minutes, then stop the loop.

Expected: a few non-200 codes or stalls at most, while the endpoint list updates, then 200s again. `KbsDown` does not fire, because one replica stayed up. Record how many requests failed and for how long.

### 1.6 Check monitoring with two replicas (No CVM)

- Counters are per pod, so dashboards should use `sum(...)`.
- `KbsDown` uses `absent(up{...} == 1)`, so it fires only when no replica is up. That is the right page for an outage, but it hides one replica being down. Optionally add a warning such as `count(up{job="trustee-operator-system/kbs"} == 1) < 2`.
- Changes made through the KBS admin API land on one replica only. Keep all configuration in the ConfigMaps and Secrets the operator mounts. The Permissive profile denies the admin API anyway.

### 1.7 Attest through two replicas (CVM)

With affinity on, start a confidential pod whose image pull needs credentials from KBS, five times. Expected: every pod starts, and `kbs_attestation_successes_total` summed over both pods goes up by 5. Then turn affinity off and repeat. Expected: some pods fail to start, which confirms 1.3 with real attestations.

### 1.8 Clean up

```bash
oc patch kbsconfig $KC -n $NS --type merge -p '{"spec":{"KbsDeploymentSpec":{"replicas":1}}}'
```

Keep `sessionAffinity: ClientIP` if you plan to run two replicas in production.

## Test 2a: chaos tests without a CVM

These eleven tests break KBS, its operator, its configuration or its monitoring, and check that it recovers. Run them in order on one replica (scale back after Test 1 first); N7 changes the node, so leave it until near the end.

| ID | Fault | What it proves |
| --- | --- | --- |
| N1 | Delete the KBS pod mid-handshake | Recovery time, and that in-flight handshakes are lost |
| N1b | Restart only the KBS container mid-handshake | Sessions survive a container restart, not a pod delete |
| N2 | Delete a generated ConfigMap | The operator restores configuration |
| N3 | Delete the generated auth secret | What happens to the admin key |
| N4 | Delete the KbsConfig | Whether manual KbsConfig settings survive |
| N5 | Delete the operator pod | KBS keeps serving without its operator |
| N6 | Scale KBS to zero | `KbsDown` fires and pages |
| N7 | Drain the node running KBS | Outage length for a single replica |
| N8 | Old protocol version | `KbsAuthErrors` fires |
| N9 | Handshake flood | Memory and latency under load |
| N10 | Malformed and oversized requests | KBS rejects bad input without crashing |

### N1: delete the KBS pod mid-handshake

1. Start a handshake and keep its cookie, through a port-forward to the pod:

   ```bash
   P=$(oc get pod -n $NS -l app=kbs -o jsonpath='{.items[0].metadata.name}')
   oc port-forward -n $NS pod/$P 18080:8080 >/dev/null & sleep 2
   curl -s -c jar -X POST localhost:18080/kbs/v0/auth -H 'content-type: application/json' -d "$AUTH"
   kill %1
   ```
2. Delete the pod and time the recovery:

   ```bash
   date; oc delete pod -n $NS $P
   oc wait -n $NS --for=condition=Ready pod -l app=kbs --timeout=300s; date
   ```
3. Use the old cookie against the new pod, then read its counters:

   ```bash
   P=$(oc get pod -n $NS -l app=kbs -o jsonpath='{.items[0].metadata.name}')
   oc port-forward -n $NS pod/$P 18080:8080 >/dev/null & sleep 2
   curl -s -b jar localhost:18080/kbs/v0/resource/default/attestation-status/status
   curl -s localhost:18080/metrics | grep -E '^kbs_(auth_requests|attestation_errors)_total'
   kill %1
   ```

Expected: a new pod is Ready in under a minute. The old cookie is refused (TokenNotFound) and `kbs_attestation_errors_total` is 1, because the new pod never saw that session. All counters restart from zero, since they live in memory. `KbsDown` does not fire, because the outage was under 5 minutes.

Pass if: recovery time is recorded, and no alert fired for a restart under 5 minutes. A real CVM would have to restart its handshake; whether CDH retries on its own is checked in C3.

### N1b: restart only the KBS container mid-handshake

The session store is an `emptyDir` volume, which belongs to the pod, not the container. A crash or OOM kill restarts the container in the same pod, so sessions should survive it. Run all three steps within 5 minutes: KBS expires a session 5 minutes after the handshake.

1. Start a handshake on one pod and note its restart count:

   ```bash
   P=$(oc get pod -n $NS -l app=kbs -o jsonpath='{.items[0].metadata.name}')
   rc() { oc get pod -n $NS $P -o jsonpath='{.status.containerStatuses[?(@.name=="kbs")].restartCount}'; }
   R=$(rc); echo "restarts: $R"
   oc port-forward -n $NS pod/$P 18080:8080 >/dev/null & sleep 2
   rm -f jar
   curl -s -c jar -X POST localhost:18080/kbs/v0/auth -H 'content-type: application/json' -d "$AUTH"
   grep kbs-session-id jar
   kill %1
   ```
2. Stop the KBS process so the kubelet restarts the container, and wait until it is back:

   ```bash
   oc exec -n $NS $P -c kbs -- sh -c 'kill 1'
   until [ "$(rc)" -gt "$R" ]; do sleep 2; done
   oc wait -n $NS --for=condition=Ready pod/$P --timeout=120s
   ```
3. Use the old cookie on the same pod, then read its counter:

   ```bash
   oc port-forward -n $NS pod/$P 18080:8080 >/dev/null & sleep 2
   curl -s -b jar localhost:18080/kbs/v0/resource/default/attestation-status/status
   curl -s localhost:18080/metrics | grep '^kbs_attestation_errors_total'
   kill %1
   ```

Expected: the same pod name, with its restart count up by 1. The counters start again from zero with the new process. The request is refused with `TokenNotFound`, but `kbs_attestation_errors_total` stays at 0, because KBS finds the session in the pod’s volume. A 1 means sessions do not survive a container restart in this build.

Pass if: the counter stays at 0. If the image has no `sh`, or KBS ignores the signal, record that and skip the test. Together with N1 this tells you what a guest mid-attestation loses: nothing on a KBS crash, its session on a pod reschedule (checked with a real guest in C3).

### N2: delete a generated ConfigMap

```bash
oc get cm trusteeconfig-resource-policy -n $NS -o jsonpath='{.data}' | sha256sum
oc delete cm trusteeconfig-resource-policy -n $NS
sleep 30
oc get cm trusteeconfig-resource-policy -n $NS -o jsonpath='{.data}' | sha256sum
```

Expected: the operator recreates the ConfigMap within seconds, because it watches the objects it owns. The hash matches only if nobody edited the policy: the recreated copy holds the operator’s default content, so a hand-edited policy is lost. The recreate also rolls KBS: the operator writes each owned ConfigMap’s and Secret’s resourceVersion into the pod template annotation kbs.confidentialcontainers.org/configmap-versions (and secret-versions), so any new version, even with the same content, starts a new ReplicaSet and drops every session, as in N1. Editing a policy, reference values or kbs-config does the same.

Pass if: the ConfigMap comes back. Record whether the content matched; if your real policy lives in an edited ConfigMap, keep a copy in Git.

### N3: delete the generated auth secret

```bash
oc get secret trusteeconfig-auth-secret -n $NS -o jsonpath='{.data}' | sha256sum
oc delete secret trusteeconfig-auth-secret -n $NS
sleep 30
oc get secret trusteeconfig-auth-secret -n $NS -o jsonpath='{.data}' | sha256sum
```

Expected: the secret is recreated with a different hash. The operator generates a new ed25519 admin key pair, so any admin client holding the old private key stops working. The Permissive profile denies the admin API, so nothing breaks today.

Pass if: the secret comes back. Record that the key changed, and treat this secret as one to back up once the admin API is in use.

### N4: delete the KbsConfig

1. Add a setting that only lives on the KbsConfig, so you can see whether it survives:

   ```bash
   oc patch kbsconfig $KC -n $NS --type merge -p '{"spec":{"KbsEnvVars":{"CHAOS_MARKER":"n4"}}}'
   oc rollout status deploy/trustee-deployment -n $NS
   ```
2. Delete it and watch:

   ```bash
   date; oc delete kbsconfig $KC -n $NS
   oc get pod -n $NS -l app=kbs -w    # one type per watch; Ctrl-C once the new pod is Ready
   ```
3. Once KBS is Ready again, check the marker:

   ```bash
   oc get kbsconfig $KC -n $NS -o jsonpath='{.spec.KbsEnvVars}{"\n"}'
   # outage = Ready time minus the delete time printed in step 2
   oc get kbsconfig,deploy,svc -n $NS -o custom-columns=KIND:.kind,NAME:.metadata.name,CREATED:.metadata.creationTimestamp
   oc get pod -n $NS -l app=kbs -o jsonpath='{.items[0].status.conditions[?(@.type=="Ready")].lastTransitionTime}{"\n"}'
   ```

Expected: `TrusteeConfig` recreates the KbsConfig. The Deployment and Service belong to the KbsConfig, so they are deleted and recreated too, which means a short outage. The marker is gone, because the new KbsConfig is built from `TrusteeConfig` alone.

Pass if: KBS comes back on its own. If the marker is lost, record it as a finding with an action: settings you add to the KbsConfig by hand also vanish, including replicas and the VCEK secrets in `kbsLocalCertCacheSpec` for a disconnected cluster. Keep them in Git and re-apply them.

### N5: delete the operator pod

1. In one terminal, send one handshake a second through the Service and print each status code. Leave it running:

   ```bash
   oc exec -n $NS kbs-client -- bash -c 'while true; do
     curl -s -o /dev/null -w "%{http_code} " -X POST http://kbs-service:8080/kbs/v0/auth \
       -H "content-type: application/json" -d "{\"version\":\"0.4.0\",\"tee\":\"snp\",\"extra-params\":\"\"}"
     sleep 1; done'
   ```
2. Delete the operator: `oc delete pod -n $NS -l control-plane=controller-manager`. If that matches nothing, take the name from `oc get pod -n $NS`.
3. Watch the loop for 2 minutes.

Expected: every handshake still returns 200, because KBS does not depend on its operator at runtime. The operator pod comes back.

Pass if: no failed requests.

### N6: scale KBS to zero and wait for the page

```bash
oc patch kbsconfig $KC -n $NS --type merge -p '{"spec":{"KbsDeploymentSpec":{"replicas":0}}}'
```

Watch Observe → Alerting for 6 minutes (clear the Source: Platform filter to see `KbsDown`). Once it is Firing, scale back to 1 and wait for KBS to be Ready:

```bash
oc patch kbsconfig $KC -n $NS --type merge -p '{"spec":{"KbsDeploymentSpec":{"replicas":1}}}'
oc rollout status deploy/trustee-deployment -n $NS
```

Expected: `KbsDown` moves to Pending, then Firing after 5 minutes, and resolves after you scale back.

Pass if: the alert fired and reached wherever alerts are routed (email, Slack, etc.). If it showed in the console but reached no one, alert routing needs setting up.

### N7: drain the node running KBS

On a three-node cluster every node is also a control-plane node, so drain only in a maintenance window.

```bash
N=$(oc get pod -n $NS -l app=kbs -o jsonpath='{.items[0].spec.nodeName}')
oc adm cordon $N
# kbs-client is a bare pod, so drain refuses to delete it; move it off the node first
if [ "$(oc get pod kbs-client -n $NS -o jsonpath='{.spec.nodeName}')" = "$N" ]; then
  oc delete pod kbs-client -n $NS
  oc run kbs-client -n $NS --image=registry.access.redhat.com/ubi9/ubi --restart=Never -- sleep infinity
  oc wait -n $NS --for=condition=Ready pod/kbs-client --timeout=120s
fi
date; oc adm drain $N --ignore-daemonsets --delete-emptydir-data --timeout=10m
oc wait -n $NS --for=condition=Ready pod -l app=kbs --timeout=300s; date
oc adm uncordon $N
```

Expected: KBS reschedules to another node, with an outage of about one pod start. With two replicas on different nodes (Test 1), there is no outage.

Pass if: outage time is recorded, and is acceptable for the workloads that depend on KBS.

### N8: protocol version mismatch

```bash
oc exec -n $NS kbs-client -- curl -s -X POST http://kbs-service:8080/kbs/v0/auth \
  -H 'content-type: application/json' -d '{"version":"0.0.1","tee":"snp","extra-params":""}'
```

Expected: an error response, `kbs_auth_errors_total` goes up by 1, and `KbsAuthErrors` fires within a couple of minutes, then clears about 10 minutes later. This is what a kata-containers and Trustee version mismatch looks like after an upgrade.

Pass if: the alert fired.

### N9: handshake flood

Each handshake creates a session that KBS holds in memory until it expires. This checks what a burst does to the pod.

1. Terminal 1: record the baseline and whether KBS has a memory limit:

   ```bash
   oc adm top pod -n $NS -l app=kbs
   oc get deploy trustee-deployment -n $NS -o jsonpath='{..resources}{"\n"}'
   ```
2. Terminal 2: watch memory while the flood runs. Leave it running until step 4:

   ```bash
   while true; do date +%T; oc adm top pod -n $NS -l app=kbs --no-headers; sleep 10; done
   ```
3. Terminal 1: send 5000 handshakes, 50 at a time. It prints a count per status code:

   ```bash
   oc exec -n $NS kbs-client -- bash -c 'seq 5000 | xargs -P 50 -I{} curl -s -o /dev/null -w "%{http_code}\n" \
     -X POST http://kbs-service:8080/kbs/v0/auth -H "content-type: application/json" \
     -d "{\"version\":\"0.4.0\",\"tee\":\"snp\",\"extra-params\":\"\"}" | sort | uniq -c'
   ```
4. Terminal 1, right after the flood and again 10 minutes later, once sessions have expired:

   ```bash
   oc adm top pod -n $NS -l app=kbs
   oc get pod -n $NS -l app=kbs     # restarts?
   ```

During and after the flood, query `histogram_quantile(0.99, sum by (le) (rate(kbs_http_request_duration_seconds_bucket[1m])))` in Observe → Metrics for p99 latency. `oc adm top` refreshes about every 15–60 s, so terminal 2 shows the trend, not every spike.

Expected: all 5000 return 200; memory rises and falls back once sessions expire; no restart. Record the memory limit from step 1.

Pass if: no OOMKill or restart, and memory returns close to baseline. If memory keeps climbing, KBS has no protection against a handshake flood, and access to port 8080 should be limited to the namespaces that run confidential workloads.

### N10: malformed and oversized requests

```bash
K=http://kbs-service:8080/kbs/v0
oc exec -n $NS kbs-client -- bash -c "
curl -s -o /dev/null -w '%{http_code} not json\n' -X POST $K/auth -H 'content-type: application/json' -d 'garbage'
curl -s -o /dev/null -w '%{http_code} empty\n' -X POST $K/auth -H 'content-type: application/json' -d '{}'
curl -s -o /dev/null -w '%{http_code} no cookie\n' $K/resource/default/attestation-status/status
head -c 5000000 /dev/zero | tr '\0' a > /tmp/big
curl -s -o /dev/null -w '%{http_code} 5MB body\n' -X POST $K/auth -H 'content-type: application/json' --data-binary @/tmp/big"
oc get pod -n $NS -l app=kbs
```

Expected: every request gets a 4xx (a 413 or 400 for the 5 MB body), no 5xx, no secret, and no pod restart.

Pass if: KBS rejects each request and stays up. Any 5xx or restart is a finding.

## Test 2b: chaos tests that need a CVM

These eight tests need a confidential VM on AMD SEV-SNP hardware, because they depend on real evidence reaching KBS. They test the property the security team cares about most: when something breaks, no secret is released.

**Read before testing: run C5 to C7 on the Restricted profile.** In upstream KBS, `kbs_attestation_failures_total` only counts evidence that cannot be verified at all, such as a bad signature or a missing VCEK. Evidence that verifies but does not match the reference values still gets a token, marked not “affirming”, and counts as an attestation success. The resource policy then decides. The Permissive profile’s policy is `default allow = true`, so it releases the secret anyway. The Restricted profile’s policy denies any token that is not affirming, and that denial shows up as `kbs_policy_violations_total`.

### Hardware and setup needed

- A worker with an AMD EPYC Milan, Genoa or Turin CPU, SEV-SNP enabled in BIOS, and OSC configured for the `kata-cc` runtime class.
- That node’s VCEK certificate staged in Trustee for a disconnected cluster: a Secret listed in `kbsLocalCertCacheSpec`.
- A test image in a registry that needs credentials, with those credentials stored as a KBS secret, so the pod cannot start without attesting.
- `TrusteeConfig` with `profileType: Restricted` (HTTPS secret required) for C5 to C7. C1 to C4 and C8 work on either profile.

| ID | Fault | Expected outcome |
| --- | --- | --- |
| C1 | None: baseline | Pod starts after attesting |
| C2 | KBS down while the pod starts | Pod does not start; no secret released |
| C3 | KBS restarted mid-attestation | Record whether the guest retries on its own |
| C4 | KBS restarted while the pod holds a token | Record whether the old token is accepted |
| C5 | VCEK missing or for the wrong firmware | Attestation fails; `KbsAttestationFailures` fires |
| C6 | Reference values do not match | Secret refused; `KbsResourcePolicyViolations` fires |
| C7 | Resource policy denies the secret | Secret refused; `KbsResourcePolicyViolations` fires |
| C8 | Network blocked between the pod and KBS | Pod does not start |

### C1: baseline

Create the test pod with `runtimeClassName: kata-cc`. Expected: the pod reaches Running; `kbs_attestation_successes_total{tee_type="snp"}` and `kbs_resource_reads_total` each go up by 1. Every later test is compared with this run.

### C2: KBS down while the pod starts

1. Scale KBS to 0, as in N6.
2. Create the test pod and watch it for 5 minutes: `oc get pod -w` and `oc describe pod`.
3. Scale KBS back to 1 and keep watching.

Expected: the pod stays in an image-pull or container-create error while KBS is down, and no credentials leave Trustee. Record whether the pod recovers by itself once KBS returns, and how long that takes.

### C3: KBS restarted mid-attestation

Create the test pod and delete the KBS pod a few seconds later, during the handshake. Expected: the handshake is lost, as N1 showed. Record whether the guest’s Confidential Data Hub retries and the pod starts once KBS is back, or whether the pod must be recreated.

### C4: KBS restarted while the pod holds a token

1. With the pod Running, fetch a second secret from inside it, through the Confidential Data Hub: `curl http://127.0.0.1:8006/cdh/resource/default/<secret>/<key>`.
2. Delete the KBS pod and wait for the new one.
3. Fetch the same secret again within the token’s 5-minute lifetime.

Expected: on Permissive, the fetch works, because KBS trusts the key embedded in the token header (`insecure_header_jwk = true`). On Restricted, it depends on whether the token-signing key survives a restart. Without a configured signing key, upstream generates a new one at each start, so the guest has to attest again. Record which happened, and repeat with two replicas.

### C5: VCEK missing or for the wrong firmware

1. Remove the VCEK secret from `kbsLocalCertCacheSpec`, or replace it with a certificate for another TCB version, to simulate a BIOS update that was not followed by a new certificate.
2. Create the test pod.
3. Restore the correct certificate and create the pod again.

Expected: on a disconnected cluster, KBS cannot fetch the certificate from AMD either, so verification fails. `kbs_attestation_failures_total{tee_type="snp"}` appears and `KbsAttestationFailures` fires, including for this first failure. The pod does not start. After restoring, C1’s result returns.

### C6: reference values do not match

Change one SNP reference value in `trusteeconfig-rvps-reference-values`, such as the launch measurement, then create the test pod.

Expected on Restricted: attestation “succeeds” with a non-affirming result; the resource request is denied; `kbs_policy_violations_total` goes up and `KbsResourcePolicyViolations` fires; `KbsAttestationFailures` does **not** fire. Repeat on Permissive and record whether the secret is released. If it is, that confirms Permissive must never be used outside a lab.

### C7: resource policy denies the secret

Edit the resource policy so it no longer allows the test secret’s path, then create the test pod. Expected: the secret is refused, `KbsResourcePolicyViolations` fires, and the pod does not start.

### C8: network blocked between the pod and KBS

The operator’s `kbs-allow-ingress` policy allows any client, and NetworkPolicies only add permissions, so a new policy cannot block it. Instead, block traffic leaving the workload’s namespace with an egress policy that leaves out the KBS service, then create the test pod.

Expected: the pod does not start and no secret is released. Record how the failure appears in `oc describe pod`, so support staff can recognise it.

## Results log

Fill in one row per run. Put the observed time, counter change or alert in Result, and anything unexpected in Notes.

| ID | Needs | Date | Result | Alert fired | Notes |
| --- | --- | --- | --- | --- | --- |
| 1.1 Scale to 2 | No CVM |  |  |  | Same node? |
| 1.2 Session in one pod | No CVM | 2026-12-21 | Pass: pod B errors 0 → 1, pod A 0 → 0; both TokenNotFound | None | First run void: $AUTH was empty. KBS log: session storage LocalFs |
| 1.3 No affinity | No CVM | 2026-12-21 | Pass: 10 of 20 failed. Per pod since start 7 and 4 (11, 1 of them from 1.2); 5m increase read 10.77 | None | 10 of 20 errors, both pods hit |
| 1.3b One connection | No CVM | 2026-12-21 | Pass: 0 errors in 5 runs of 20; every line printed 2 (connection reused, cookie sent) | None | No affinity needed while the connection is kept |
| 1.4 ClientIP affinity | No CVM |  |  |  | Reverted by operator? |
| 1.5 Fail over | No CVM | 2026-12-21 | Pass: every request 200, no stalls, while both original replicas were deleted one after the other | None | 0 failed requests. Operator pod showed 448 restarts in 6d18h: CPU overcommit on the host, see Known environment issues |
| 1.7 Attest via 2 replicas | CVM |  |  |  |  |
| N1 Pod delete | No CVM | 2026-12-21 | Pass: new pod Ready in 13 s. Old cookie refused with TokenNotFound; new pod attestation errors 1, auth requests 0 | None (13 s outage, under the 5 min `for`) | Recovery 13 s (08:14:42 delete to 08:14:55 Ready). First test on the reinstalled cluster |
| N1b Container restart | No CVM | 2026-12-21 | Pass: after `kill 1` the restarted kbs container found the old session; attestation errors stayed 0 (TokenNotFound, session not attested) | None | Session kept: tmpfs emptyDir outlives the container, not the pod. First try void: port 18080 held by a leftover port-forward and $AUTH empty |
| N2 ConfigMap delete | No CVM | 2026-12-21 | Pass: `trusteeconfig-resource-policy` recreated within 30 s; data hash identical before and after (b4e8bc41…). KBS rolled out to a new ReplicaSet at 14:04:00Z | None | Content kept, as the policy was the operator default. Pod template annotation `configmap-versions` changed resource-policy 40949 to 60920, so KBS restarted and sessions were lost. Not tested: a hand-edited policy |
| N3 Auth secret delete | No CVM | 2026-12-21 | Pass: `trusteeconfig-auth-secret` recreated within 30 s with a new key pair (hash 1abbbc8a… to c7866973…) | None | Key changed. KBS did not roll (no new ReplicaSet; the secret is not in the `secret-versions` annotation), so the running KBS likely keeps the old public key until its next rollout. To rotate on purpose, edit the secret and run `oc rollout restart` |
| N4 KbsConfig delete | No CVM | 2026-12-21 | Pass: KbsConfig recreated from TrusteeConfig and KBS back on its own (new pod Ready within 27 s of the check). Finding: CHAOS\_MARKER lost; `KbsEnvVars` reset to `{"RUST_LOG":"debug"}` | None | Marker lost: hand-made KbsConfig settings (replicas, env, `kbsLocalCertCacheSpec`) must live in Git. Outage seconds not yet measured. Watch step fixed: `oc get -w` takes one type |
| N5 Operator delete | No CVM | 2026-12-22 | Pass: 182 of 182 handshakes returned 200 (about 3 min) while the operator pod was deleted; operator back in 22 s | None | KBS does not depend on the operator at runtime. Matches the operator’s own leader-election restarts (7 by then), none of which touched KBS |
| N6 Scale to 0 | No CVM | 2026-12-22 | Partial: `KbsDown` fired (Critical, Source User). Resolve after scale-back and delivery to a receiver not yet confirmed | KbsDown fired | Alert routed? Check with `amtool alert query` and the `alertmanager-main` receiver config |
| N7 Node drain | No CVM | 2026-12-22 | Pass: KBS moved from worker2 to worker3; new pod created 10:24:11Z, Ready 10:24:34Z. worker2 uncordoned | None | Outage about 23 s (one pod start). First drain blocked by the bare kbs-client pod on the same node; step updated to move it first. Operator moved too and restarted once after the move |
| N8 Version mismatch | No CVM | 2026-12-22 | Pass: request rejected with “KBS Client Protocol Version Mismatch: expect =0.4.0 while the request is 0.0.1” | KbsAuthErrors fired (Warning, Source User), cleared after about 10 min | KBS demands an exact protocol match (`=0.4.0`), so a guest-components and Trustee version skew fails every handshake. Alert cleared by itself after about 10 min |
| N9 Handshake flood | No CVM | 2026-12-22 | Pass: 5000 of 5000 returned 200. Memory 6 Mi to 31 Mi, back to 7 Mi at 05:59:48 (about 5.5 min after the flood, when sessions expired); no restart | None | Peak 31 Mi (about 5 KB per session), CPU 101m; p99 3 ms. No memory request or limit on KBS. Expired sessions are removed, so a burst is bounded by the 5 min timeout, not unbounded |
| N10 Bad input | No CVM | 2026-12-22 | Pass: not JSON 401, empty JSON 401, resource without cookie 401, 5 MB body 413. No 5xx, no secret returned, no restart | None | KBS answers malformed handshakes with 401, not 400. The body size limit sits below 5 MB |
| C1 Baseline | CVM |  |  |  |  |
| C2 KBS down at start | CVM |  |  |  | Self-recovered? |
| C3 Restart mid-attest | CVM |  |  |  | Guest retried? |
| C4 Token after restart | CVM |  |  |  | Token accepted? |
| C5 VCEK missing | CVM |  |  |  |  |
| C6 Reference mismatch | CVM |  |  |  | Permissive released? |
| C7 Policy denial | CVM |  |  |  |  |
| C8 Network blocked | CVM |  |  |  |  |

## Sources

- [trustee-operator: sticky sessions and HA](https://github.com/confidential-containers/trustee-operator/blob/main/docs/sticky-sessions.md)
- [trustee-operator: reconciliation behaviour](https://github.com/confidential-containers/trustee-operator/blob/main/docs/reconciliation-loop-behavior.md)
- [trustee-operator: generated vs user-configurable KbsConfig fields](https://github.com/confidential-containers/trustee-operator/blob/main/docs/kbs-config-merge-strategy.md)
- [trustee: KBS attestation and session code](https://github.com/confidential-containers/trustee/blob/main/kbs/src/attestation/backend.rs)
- [Red Hat: OpenShift sandboxed containers 1.11 and Red Hat build of Trustee 1.0](https://www.redhat.com/de/blog/red-hat-openshift-sandboxed-containers-111-and-red-hat-build-trustee-10-accelerate-confidential-computing-across-hybrid-cloud)
- [NVIDIA: failure modes and acceptance tests for confidential computing](https://docs.nvidia.com/reference-architectures/deploying-proprietary-models-confidential-compute-self-hosted-kubernetes/appendix-e)
- Monitoring manifests and README: [`coco/trustee/monitoring` on main](https://github.com/sadiquepp/openshift/tree/main/coco/trustee/monitoring)
