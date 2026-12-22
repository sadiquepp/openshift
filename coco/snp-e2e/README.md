# Confidential containers on AMD SEV-SNP bare metal, end to end

This runbook sets up a bare-metal AMD SEV-SNP cluster in four parts:

1. OpenShift sandboxed containers (OSC) with the `kata-cc` runtime class.
2. Red Hat build of Trustee.
3. Initdata that tells each confidential VM (CVM) where Trustee is.
4. A `hello-openshift` pod whose image sits in a **private registry**.

The pod has no pull secret. Its CVM attests to Trustee, receives the registry credentials, and pulls the image from inside the VM.

The steps follow the OSC 1.14 bare-metal and Trustee bare-metal guides on docs.redhat.com (links in [Sources](#sources)), adapted to the lab's TrusteeConfig setup in [`coco/trustee/1.3.0`](https://github.com/sadiquepp/openshift/tree/main/coco/trustee/1.3.0). The layered RHCOS image in [`coco/README.md`](https://github.com/sadiquepp/openshift/blob/main/coco/README.md) is not used. Since OSC 1.13 the runtime ships in RHCOS, and the operator needs only the `osc-feature-gates` ConfigMap.

## Versions

| Component | Version | Why |
|---|---|---|
| OpenShift | **4.22.26 or later** (or 4.21.46+) | Minimum for confidential containers on bare metal with OSC 1.14. 4.22.18 is too old. |
| OSC Operator | 1.14.0 | The latest release. |
| Red Hat build of Trustee | 1.3.0 | The docs say the Trustee Operator is not backwards-compatible: Trustee 1.3 goes with OSC 1.14, Trustee 1.2 with OSC 1.13. |
| Node Feature Discovery | the OCP 4.22 release | Labels the SNP nodes so OSC creates `kata-cc`. |

If you stay on OSC 1.13.1, install Trustee 1.2, not 1.3.0.

## Layout

```mermaid
flowchart LR
  subgraph W["SNP worker"]
    subgraph VM["Confidential VM (kata-cc)"]
      AA["Attestation Agent"] --> CDH["Confidential Data Hub"]
      CDH --> IMG["image pull in the guest"]
    end
  end
  subgraph T["trustee-operator-system"]
    KBS["KBS: kbs-service:8080"]
    S[("Secret registry-creds")]
  end
  REG[("Private registry")]
  AA -- "1. attest (SNP report + initdata)" --> KBS
  CDH -- "2. get kbs:///default/registry-creds/regcred" --> KBS
  S -.-> KBS
  IMG -- "3. pull with those credentials" --> REG
```

For this lab, Trustee runs **in the same cluster** with the Permissive profile, and the CVM reaches it at `http://kbs-service.trustee-operator-system.svc.cluster.local:8080`. Red Hat requires Trustee to run in a separate trusted environment in production. That means a separate cluster, the Restricted profile, HTTPS and a route. The Restricted variant is covered in [Production changes](#production-changes).

## Files

| File | Step |
|---|---|
| `osc-namespace.yaml`, `osc-operatorgroup.yaml`, `osc-subscription.yaml` | 3: OSC Operator 1.14.0, manual approval |
| `nfd-operator.yaml` | 4: NFD Operator |
| `nfd-instance.yaml`, `nodefeaturerule.yaml` | 4: SNP node labels |
| `osc-feature-gates.yaml` | 5: turn on confidential containers |
| `kataconfig.yaml` | 6: install `kata-cc` (reboots the nodes) |
| `initdata.toml` | 9: KBS URL, registry credentials URI, agent policy |
| `workload-namespace.yaml`, `ocp-cc-pod.yaml` | 11: attestation check pod (public image) |
| `hello-openshift.yaml` | 12: the private-registry pod and its Service |

The Trustee manifests are in [`coco/trustee/1.3.0`](https://github.com/sadiquepp/openshift/tree/main/coco/trustee/1.3.0).

## What can be done before the hardware arrives

Steps 0, 7, 8, 9 and 10 need no SNP host, so you can do them now:

- Upgrade OCP to 4.22.26 or later.
- Install Trustee.
- Prepare the private registry and the Trustee secret.
- Write initdata.
- Generate reference values. veritas runs on a workstation with internet access.

The SNP host is first needed at step 1.

---

## 0. Cluster prerequisites

- OCP 4.22.26 or later, installed with **UEFI boot**. The Assisted Installer does not enforce UEFI, and confidential containers cannot run on legacy BIOS.
- RHCOS on the workers. RHEL workers are not supported.
- `oc`, `jq`, `podman` and `skopeo` on your workstation, plus `xxd` (package `vim-common`) if you compute the PCR8 hash in step 9.

Check the version:
```bash
oc get clusterversion version -o jsonpath='{.status.desired.version}{"\n"}'
```

## 1. Set up the BIOS and check SEV-SNP on the host

Follow the server vendor's guidance for SEV-SNP. The 1.14 docs list these settings:

- Enable SEV, SEV-ES **and SEV-SNP** explicitly, not only SEV.
- Enable SMEE (Secure Memory Encryption).
- Enable or verify memory interleaving. Dell servers ship with it set to Auto or Disabled, which causes `INVALID_CONFIG`.
- Set the ASID limit so that some ASIDs are left for SEV-SNP. A value of 1 can leave none.
- Configure SNP memory coverage and the RMP table.
- Set the boot mode to UEFI.
- Set the IOMMU to non-passthrough mode if the BIOS offers that option.

Check each SNP worker:
```bash
oc debug node/<node_name> -- chroot /host bash -c "dmesg | grep -i 'efi:' | head -5"
# expected: a line such as "efi: EFI v2.7 by Dell Inc."; no efi: line means legacy BIOS

oc debug node/<node_name> -- chroot /host bash -c \
  "dmesg | grep -E 'ccp.*SEV|SEV-SNP.*RMP|kvm_amd.*SEV'"
```
Healthy output:
```
SEV-SNP: RMP table physical range [...]
ccp x:xx:xx.x: SEV API:1.xx build:x
kvm_amd: SEV-SNP enabled (ASIDs 1 - N)
```
If you see `ccp ...: SEV: failed to get status. Error: 0x3`, that is `INVALID_CONFIG`. Fix the BIOS settings above before you continue.

## 2. Install Trustee

Follow [`coco/trustee/1.3.0/README.md`](https://github.com/sadiquepp/openshift/blob/main/coco/trustee/1.3.0/README.md) steps 1 to 6. They set up the namespace and the operator pinned to 1.3.0, then a `TrusteeConfig` named `trusteeconfig` with `profileType: Permissive`, then the `kbs-client` pod.

The rest of this runbook uses these names from that setup:

| Object | Name |
|---|---|
| KbsConfig | `trusteeconfig-kbs-config` |
| RVPS ConfigMap | `trusteeconfig-rvps-reference-values` |
| Resource policy ConfigMap | `trusteeconfig-resource-policy` |
| KBS Service | `kbs-service`, port 8080 |

The docs name the KbsConfig `<name>-kbsconfig` in one place and `<name>-kbs-config` in another. Use the name the cluster shows:
```bash
NS=trustee-operator-system
KBS_CONFIG=$(oc get kbsconfig -n $NS -o jsonpath='{.items[0].metadata.name}'); echo $KBS_CONFIG
```

Check that KBS answers over **plain HTTP** at the in-cluster name the CVM will use. initdata assumes HTTP:
```bash
oc exec -n $NS kbs-client -- curl -s -X POST \
  http://kbs-service.trustee-operator-system.svc.cluster.local:8080/kbs/v0/auth \
  -H 'content-type: application/json' -d '{"version":"0.4.0","tee":"snp","extra-params":""}'
# expected: {"nonce":"...","extra-params":""}
```
If this needs HTTPS, use the [Production changes](#production-changes) form of initdata instead.

> **Note:** the Permissive profile signs attestation tokens with a key it generates at start-up and keeps only in memory. **Any KBS restart invalidates every token already issued.** Running CVMs then fail with `Failed to decode attestation token` the next time they need a secret. Don't restart KBS during this test. This is the same effect C4 in the [chaos runbook](https://github.com/sadiquepp/openshift/blob/main/coco/trustee/chaos-testing/README.md) is designed to measure.

## 3. Install the OSC Operator

```bash
oc apply -f osc-namespace.yaml -f osc-operatorgroup.yaml -f osc-subscription.yaml
oc get installplan -n openshift-sandboxed-containers-operator      # wait for one to appear
oc patch installplan -n openshift-sandboxed-containers-operator \
  $(oc get installplan -n openshift-sandboxed-containers-operator -o jsonpath='{.items[0].metadata.name}') \
  --type merge -p '{"spec":{"approved":true}}'
oc get csv -n openshift-sandboxed-containers-operator
# expected: sandboxed-containers-operator.v1.14.0 ... Succeeded
```

## 4. Install NFD and label the SNP nodes

OSC creates `kata-cc` only on nodes that carry a TEE label, and those labels come from NFD.

```bash
oc apply -f nfd-operator.yaml
oc get pods -n openshift-nfd                       # wait for nfd-controller-manager 2/2 Running
oc apply -f nfd-instance.yaml
oc apply -f nodefeaturerule.yaml
```
Relabelling can take up to a minute. Then check the labels:
```bash
oc get nodefeaturerule -n openshift-nfd           # consolidated-hardware-features
oc get nodes -L amd.feature.node.kubernetes.io/snp,feature.node.kubernetes.io/runtime.kata
oc get node <node_name> -o jsonpath='{.status.allocatable.sev-snp\.amd\.com/esids}{"\n"}'
```
Each SNP worker should show `snp=true` and `runtime.kata=true`, and a non-zero `sev-snp.amd.com/esids`. If `snp` is missing, go back to step 1: the host kernel does not see SEV-SNP as enabled.

## 5. Turn on confidential containers

```bash
oc apply -f osc-feature-gates.yaml
oc get cm osc-feature-gates -n openshift-sandboxed-containers-operator -o jsonpath='{.data}{"\n"}'
# expected: {"confidential":"true"}
```

## 6. Create the KataConfig

Creating the KataConfig **reboots the worker nodes**, which can take 10 to more than 60 minutes. To install only on the SNP nodes, label them first, then uncomment `kataConfigPoolSelector` in `kataconfig.yaml`.

```bash
oc apply -f kataconfig.yaml
watch "oc describe kataconfig | sed -n /^Status:/,/^Events/p"
```
The install is complete when every node under `kataNodes` shows as installed and `InProgress` is `False`. Then check:
```bash
oc get runtimeclass
# expected: kata and kata-cc. The docs' example output is from TDX (handler kata-tdx);
# on SNP expect handler kata-snp. Record what you see.
oc get runtimeclass kata-cc -o yaml | grep -A5 nodeSelector
```
`checkNodeEligibility: true` means `kata-cc` is created only if a node has the SNP label. If `kata-cc` is missing, check step 4.

## 7. Put hello-openshift in a private registry

Any registry that needs a login will do, for example a private Quay.io repository or the lab mirror registry. This step makes `auth.json` and copies the image across:
```bash
REG=<registry>            # e.g. quay.io, or mirror.hub.mylab.com:8443
REPO=<namespace>          # org or user on that registry
podman login --authfile auth.json $REG
skopeo copy --dest-authfile auth.json \
  docker://quay.io/openshift/origin-hello-openshift:latest \
  docker://$REG/$REPO/hello-openshift:latest
```
Make the repository **private**. Then prove that an anonymous pull now fails:
```bash
skopeo inspect docker://$REG/$REPO/hello-openshift:latest
# expected: an authentication error
skopeo inspect --authfile auth.json docker://$REG/$REPO/hello-openshift:latest | jq .Digest
# expected: a digest
```
`auth.json` is the standard `{"auths":{"<registry>":{"auth":"<base64 user:password>"}}}` file. Keep it out of Git.

If the registry's TLS certificate is signed by a private CA, for example the lab mirror registry, save that CA as `registry-ca.pem`. Pass its directory to `skopeo` with `--dest-cert-dir`/`--cert-dir` (the file there must end in `.crt`). The CVM needs the same CA too; step 9 shows how.

Also check that this registry is **not** covered by the cluster-wide pull secret. If it is, a successful pull proves nothing about Trustee:
```bash
oc get secret pull-secret -n openshift-config -o jsonpath='{.data.\.dockerconfigjson}' | base64 -d | jq -r '.auths | keys[]'
```

## 8. Store the registry credentials in Trustee

The CVM ignores the host pull secret, ICSP/IDMS mirrors and the host proxy. It gets credentials only from Trustee. The docs are explicit that credentials cannot go in initdata: the kata agent reads only `aa.toml`, `cdh.toml` and `policy.rego`, and silently ignores any other key.

```bash
oc create secret generic registry-creds --from-file=regcred=auth.json -n $NS

# Add it to kbsSecretResources without dropping existing entries, e.g. attestation-status
oc get kbsconfig $KBS_CONFIG -n $NS -o json \
  | jq '.spec.kbsSecretResources = ((.spec.kbsSecretResources // []) + ["registry-creds"] | unique)' \
  | oc replace -f -
oc get kbsconfig $KBS_CONFIG -n $NS -o jsonpath='{.spec.kbsSecretResources}{"\n"}'
```
The KBS resource URI is then `kbs:///default/registry-creds/regcred`.

Make sure `attestation-status` is also in the list, because step 11 reads it. If that secret is missing, create it:
```bash
oc get secret attestation-status -n $NS || \
  oc create secret generic attestation-status --from-literal=status=success -n $NS
```
The KbsConfig change can roll the KBS pod. Wait for it to be ready before going on:
```bash
oc rollout status deploy/trustee-deployment -n $NS
```

## 9. Write and encode initdata

[`initdata.toml`](https://github.com/sadiquepp/openshift/blob/main/coco/snp-e2e/initdata.toml) is the template from the 1.14 docs with three changes for this lab:

| Change | Why |
|---|---|
| The KBS URL is `http://kbs-service.trustee-operator-system.svc.cluster.local:8080`, not the route. | The docs suggest the in-cluster service name for same-cluster Trustee. Port 8080 is needed because this is the Service, not the route. |
| `cert` in `aa.toml` and `kbs_cert` in `cdh.toml` are removed. | The Permissive profile serves plain HTTP. The docs say to delete `kbs_cert` when KBS uses `insecure_http`. |
| `[image] authenticated_registry_credentials_uri = 'kbs:///default/registry-creds/regcred'` | Tells the Confidential Data Hub where to fetch the registry credentials. |
| `[image] extra_root_certificates`, commented out | Placeholder for a private registry CA. See below. |

`policy.rego` is the docs' version with two changes. The 1.14 docs note that their sample policy blocks the `oc exec` their own attestation check uses.

| Rule | Setting | Effect |
|---|---|---|
| `ReadStreamRequest` | `true` | `oc logs` works |
| `ExecProcessRequest` | `false`, plus an exact-command allowlist (`policy_data.allowed_commands`) | Only the two commands in step 11 can be exec'd: `curl -s http://localhost:8006/cdh/resource/default/attestation-status/status` and `nproc`. |

The allowlist is the pattern from the reference initdata used on OCP 4.20.10 with OSC 1.11.0. The command must match exactly, arguments joined by single spaces: dropping `-s` or using `127.0.0.1` instead of `localhost` is refused. A shell, or a `curl` for `registry-creds`, is also refused. That last refusal is deliberate: the workload can't read the registry login through exec.

To allow another command, add it to `allowed_commands`, then re-encode and re-run step 10.

Don't generate this file with an unquoted shell heredoc (`cat <<EOF`). The docs' CopyFile rule contains `$(sfprefix)`, `$(cpath)` and `$(bundle-id)`, which the shell would run as commands. Use `<<'EOF'`, or edit the file directly.

**Registry CA (only for a self-signed or private-CA registry).** The VM does not use the host's CA bundle or the cluster's `additionalTrustedCA`. To trust a private registry CA, uncomment `extra_root_certificates` in `cdh.toml` and replace `<registry_ca_certificate>` with the body of `registry-ca.pem`. For more than one CA, add another `"""..."""` entry, separated by a comma.
- Supply the CA that **signed** the registry certificate, not the server certificate.
- A self-signed registry certificate that has `CA:true` is rejected with `CaUsedAsEndEntity`. The guest uses rustls, which does not accept a CA certificate presented as the server's own certificate.
- Leave the block commented out for registries with a public CA. A malformed entry can break every pull.

The CA becomes part of the initdata measurement, so re-run step 10 after adding it. This key comes from upstream guest-components (`image-rs`); the Red Hat docs don't mention it. It has been tested and works on OCP 4.20 with an earlier OSC release. On OSC 1.14, step 12 confirms it: a pull from the private-CA registry with no TLS errors.

Check that the file still parses:
```bash
python3 -c "import tomllib; d=tomllib.load(open('initdata.toml','rb')); tomllib.loads(d['data']['cdh.toml']); print('ok')"
```

Encode it:
```bash
cat initdata.toml | gzip | base64 -w0 > initdata.txt
wc -c initdata.txt
```

Optional: the docs also compute a PCR8 value from the file:
```bash
hash=$(sha256sum initdata.toml | cut -d' ' -f1)
initial_pcr=0000000000000000000000000000000000000000000000000000000000000000
PCR8_HASH=$(echo -n "$initial_pcr$hash" | xxd -r -p | sha256sum | cut -d' ' -f1); echo $PCR8_HASH
```
Step 10 passes `initdata.toml` to veritas directly, so you shouldn't need this value; it is kept for reference only. That last point is my reading, not stated in the docs.

Every edit to `initdata.toml` changes its measurement. After any edit, re-encode it, re-run step 10, and recreate the pods.

## 10. Generate the reference values (RVPS)

The TrusteeConfig creates `trusteeconfig-rvps-reference-values` with an empty `reference-values.json`. veritas fills it from the OCP release payload and `initdata.toml`. Run it on a workstation with internet access, using the cluster's pull secret:

```bash
oc get secret pull-secret -n openshift-config -o jsonpath='{.data.\.dockerconfigjson}' | base64 -d > pull-secret.json
podman run \
  -v $PWD:/out:Z \
  -v ./pull-secret.json:/pull-secret.json:z \
  -v ./initdata.toml:/initdata.toml:z \
  quay.io/openshift_sandboxed_containers/coco-tools:0.5.2 \
  veritas --platform baremetal --tee snp \
  --authfile /pull-secret.json \
  --initdata /initdata.toml \
  --ocp-version <ocp_version> \
  --max-cpu-count <max_cpu_count> \
  -o /out
```
- `<ocp_version>` is the exact z-stream, for example `4.22.26`.
- `<max_cpu_count>` is the largest vCPU count any pod VM will get. The SNP launch measurement depends on the vCPU count, so this is not just a ceiling. That is my reading of SNP, not something the docs state. Check the real count with `nproc` in `ocp-cc-pod` in step 11.
- `--hw-xfam-allow` is for TDX only. Leave it out for SNP.

Check that the generated `rvps-reference-values.yaml` has `metadata.name: trusteeconfig-rvps-reference-values` and namespace `trustee-operator-system`. Then apply it and delete the pull secret:
```bash
oc apply -f rvps-reference-values.yaml
rm pull-secret.json
```
Trustee picks the new values up without a restart, but it can take a few minutes. This ConfigMap is in the KBS pod's `configmap-versions` annotation, so applying it may also roll KBS, as found in N2 of the chaos runbook. Wait for `oc rollout status deploy/trustee-deployment -n $NS`.

Regenerate the values after any change to the OCP release (kernel, initrd, firmware) or to `initdata.toml`.

**VCEK certificates.** To verify an SNP report, KBS needs the VCEK certificate for each host. If KBS can reach `kdsintf.amd.com`, no setup is needed. If not, pre-stage the certificates as the disconnected guide describes. The steps are: get each node's VCEK URL with `coco-tools /tools/snphost show vcek-url`, download it as `vcek.der`, put each in a Secret, and mount it under `/opt/confidential-containers/attestation-service/kds-store/vcek/<hardware_id>` with `kbsLocalCertCacheSpec` on the KbsConfig.

## 11. Check attestation with a public image

Create the workload namespace and the check pod. The pod uses the public UBI image, so it needs no credentials and tests attestation on its own:
```bash
oc apply -f workload-namespace.yaml
sed "s|<initdata_string>|$(cat initdata.txt)|" ocp-cc-pod.yaml | oc apply -f -
oc get pod ocp-cc-pod -n coco-e2e -w          # Running, usually in under a minute
oc get pod ocp-cc-pod -n coco-e2e -o jsonpath='{.spec.runtimeClassName}{" "}{.spec.nodeName}{"\n"}'
```
Fetch a secret through the CVM's Confidential Data Hub:
```bash
# Type these exactly: the policy allows only these two exact commands
oc exec -n coco-e2e ocp-cc-pod -- curl -s http://localhost:8006/cdh/resource/default/attestation-status/status
# expected: success
oc exec -n coco-e2e ocp-cc-pod -- nproc       # the vCPU count to give veritas
```
Then check from the Trustee side:
```bash
oc logs -n $NS -l app=kbs --since=10m | grep -i -E 'attest|resource|error' | tail -20
oc exec -n $NS kbs-client -- curl -s http://kbs-service:8080/metrics \
  | grep -E 'kbs_attestation_(successes|failures)_total|kbs_resource_reads_total'
# expected: kbs_attestation_successes_total{tee_type="snp"} >= 1
```
If `success` comes back, the CVM attested as SNP and received a secret, so the whole path from CVM to Trustee works. If the pod stays in `ContainerCreating`, see [Troubleshooting](#troubleshooting).

## 12. Run hello-openshift from the private registry

The pod has **no `imagePullSecrets`**, there is no pull secret in `coco-e2e`, and step 7 confirmed that the cluster pull secret doesn't cover the registry.

```bash
oc get secrets -n coco-e2e --field-selector type=kubernetes.io/dockerconfigjson   # expected: none
sed -e "s|<initdata_string>|$(cat initdata.txt)|" \
    -e "s|<registry>/<namespace>|$REG/$REPO|" hello-openshift.yaml | oc apply -f -
oc get pod hello-openshift -n coco-e2e -w
```
Expected: the pod reaches `Running`. Then check it serves:
```bash
oc exec -n $NS kbs-client -- curl -s http://hello-openshift.coco-e2e.svc:8080
# expected: Hello OpenShift!
oc logs -n coco-e2e hello-openshift        # works because ReadStreamRequest is true
```

### Prove the credentials came from Trustee

| Check | Command | Expected |
|---|---|---|
| KBS released `registry-creds` | `oc logs -n $NS -l app=kbs --since=10m \| grep -i registry-creds` | A resource request for `default/registry-creds/regcred` |
| Resource read counter went up | the metrics `curl` from step 11 | `kbs_resource_reads_total` higher than after step 11 |
| Pod events | `oc describe pod hello-openshift -n coco-e2e \| sed -n '/Events/,$p'` | Record the `Pulling` and `Pulled` lines. With guest pull, the image is fetched inside the VM. |
| Image on the host | `oc debug node/<node> -- chroot /host crictl images \| grep hello-openshift` | Record what you see. The docs say kata-cc pulls in the guest. Whether CRI-O also keeps a host-side record is not documented. |

**Negative test (optional).** Remove `registry-creds` from the list, then recreate the pod:
```bash
oc get kbsconfig $KBS_CONFIG -n $NS -o json \
  | jq '.spec.kbsSecretResources -= ["registry-creds"]' | oc replace -f -
oc rollout status deploy/trustee-deployment -n $NS
oc delete pod hello-openshift -n coco-e2e
sed -e "s|<initdata_string>|$(cat initdata.txt)|" -e "s|<registry>/<namespace>|$REG/$REPO|" hello-openshift.yaml | oc apply -f -
oc describe pod hello-openshift -n coco-e2e | sed -n '/Events/,$p'
```
Expected: the pull fails, and the pod stays in `ContainerCreating` or `CreateContainerError` with an auth or not-found error. Put `registry-creds` back with the `jq ... + ["registry-creds"]` command from step 8 to restore it.

## Results log

| Step | Date | Result | Notes |
|---|---|---|---|
| 1 BIOS / dmesg |  |  | CPU model, BIOS version |
| 4 NFD labels |  |  | `esids` value |
| 6 KataConfig |  |  | Reboot time |
| 10 veritas |  |  | OCP z-stream, `max-cpu-count` |
| 11 Attestation |  |  | `success`? Metrics after |
| 12 hello-openshift |  |  | Time to Running, KBS log line |
| 12 Negative test |  |  | Error shown |

After step 12 passes, the CVM tests in the [chaos runbook](https://github.com/sadiquepp/openshift/blob/main/coco/trustee/chaos-testing/README.md) (Test 2b, C1 to C8) can run on this setup.

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `kata-cc` runtime class missing | No node has `amd.feature.node.kubernetes.io/snp=true` (step 4), or the KataConfig is still in progress. |
| Pod stuck in `ContainerCreating`, QEMU killed | The memory limit is below the VM RAM. SNP pins all VM memory at launch, so keep `limits.memory` ≥ `default_memory` + 512 Mi. Set CPU and memory requests equal to their limits (Guaranteed QoS), or the OOM killer can choose QEMU under node pressure. The evidence is in the node's kernel log. |
| `oc exec` refused by policy | The command is not in `allowed_commands`, or differs by even one argument. Copy it exactly from step 11. |
| `oc logs` refused by policy | `ReadStreamRequest` is `false` in `policy.rego`. |
| CDH `curl` hangs or fails; KBS log shows nothing | The CVM can't reach KBS. Check the URL and port in `initdata.toml`, and run the HTTP check from step 2. With HTTPS, the certificate SANs must match the hostname in initdata, or TLS fails silently inside the VM. |
| KBS log shows attestation failing | Reference values don't match: re-run veritas for the exact OCP version, vCPU count and current `initdata.toml`. Or the VCEK is unavailable (no access to AMD KDS and nothing pre-staged). |
| `Failed to decode attestation token` | KBS restarted under the Permissive profile, which uses an ephemeral signing key. Recreate the pod. For production, set `attestationTokenVerificationSpec`. |
| Image pull `unauthorized` | `registry-creds` is not in `kbsSecretResources`, the URI in `cdh.toml` is wrong, or the image name lacks the full registry host. Mirror rewrites don't apply in the VM. |
| Image pull fails with `x509`/`UnknownIssuer`, or `CaUsedAsEndEntity` | The registry uses a private CA. Add it with `extra_root_certificates` (step 9). For `CaUsedAsEndEntity`, the registry certificate is self-signed with `CA:true`: use a CA-signed certificate instead. |
| Image pull times out | A proxied network: the VM doesn't inherit the host proxy. Add `[image.image_pull_proxy]` to `cdh.toml` (see the docs template). |

Collect data for a support case with `must-gather`. Both OSC and Trustee support it (see the docs' Troubleshoot section).

## Production changes

- Run Trustee in a separate trusted cluster, with `profileType: Restricted`, `httpsSpec.tlsSecretName` and `attestationTokenVerificationSpec.tlsSecretName`. The token key then survives KBS restarts. The docs' `openssl` commands make a certificate whose SAN is `kbs-route-trustee-operator-system.<apps domain>`.
- In initdata, use `https://<route host>` and put the KBS certificate back as `cert` in `aa.toml` and `kbs_cert` in `cdh.toml`.
- Empty `allowed_commands`, or keep only what operations really need, and decide whether `ReadStreamRequest` (logs) should stay `true`. Re-encode initdata and re-run veritas.
- Replace the allow-all resource policy so that a resource is released only after attestation succeeds.

## Sources

- OSC 1.14, Deploy confidential workloads on bare metal: [Prepare cluster](https://docs.redhat.com/en/documentation/openshift_sandboxed_containers/1.14/extend-cc_metal_prepare), [Install Operators](https://docs.redhat.com/en/documentation/openshift_sandboxed_containers/1.14/extend-cc_metal_install_operators), [TEE auto-detection](https://docs.redhat.com/en/documentation/openshift_sandboxed_containers/1.14/extend-cc_metal_configure_tee_auto_detection), [Configure confidential container support](https://docs.redhat.com/en/documentation/openshift_sandboxed_containers/1.14/extend-cc_metal_configure_cc), [Initialize pods (KataConfig, initdata, registry credentials, attestation check)](https://docs.redhat.com/en/documentation/openshift_sandboxed_containers/1.14/extend-cc_metal_configure_runtime), [Deploy confidential workloads](https://docs.redhat.com/en/documentation/openshift_sandboxed_containers/1.14/extend-cc_metal_deploy_workloads)
- OSC 1.14 Trustee on bare metal: [Install](https://docs.redhat.com/en/documentation/openshift_sandboxed_containers/1.14/secure-trustee_metal_install), [TrusteeConfig](https://docs.redhat.com/en/documentation/openshift_sandboxed_containers/1.14/secure-trustee_metal_configure_trusteeconfig), [Verification keys, policies and RVPS](https://docs.redhat.com/en/documentation/openshift_sandboxed_containers/1.14/secure-trustee_metal_configure_verification)
- [OSC 1.14 compatibility](https://docs.redhat.com/en/documentation/openshift_sandboxed_containers/1.14/plan-con_compatibility_with_openshift_cc) (OCP minimums; Trustee 1.3 goes with OSC 1.14)
- Registry CA key: [guest-components `confidential-data-hub/example.config.toml`](https://github.com/confidential-containers/guest-components/blob/main/confidential-data-hub/example.config.toml) (`[image] extra_root_certificates`), upstream
- [OSC 1.13 disconnected SNP: VCEK certificates](https://docs.redhat.com/en/documentation/openshift_sandboxed_containers/1.13/disconnected_environments-disconnected_trustee_metal_configure_snp)
