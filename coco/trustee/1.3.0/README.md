# Red Hat build of Trustee 1.3.0 with TrusteeConfig

Install the Red Hat build of Trustee 1.3.0 and bring up KBS from a single `TrusteeConfig`. The operator generates the KBS configuration, admin key, policies, reference values and the `KbsConfig` itself, so no hand-written KBS TOML is needed.

Tested on OCP 4.22.18 with OpenShift sandboxed containers 1.13.1 and `profileType: Permissive`. The Permissive profile is for labs only: plain HTTP, an allow-all resource policy and debug logging.

## Files

| File | What it does |
|---|---|
| `ns.yaml` | Namespace `trustee-operator-system` |
| `og.yaml` | OperatorGroup for that namespace |
| `subscription.yaml` | Subscription to `trustee-operator.v1.3.0`, manual approval |
| `trusteeconfig.yaml` | `TrusteeConfig` with the Permissive profile |
| `kbs-client.yaml` | Optional test pod for reaching KBS from inside the cluster |

## Steps

1. Install the operator and approve its install plan. Manual approval keeps the operator on 1.3.0 until you approve an upgrade.
   ```bash
   oc apply -f ns.yaml -f og.yaml -f subscription.yaml
   oc get installplan -n trustee-operator-system        # wait for one to appear
   oc patch installplan -n trustee-operator-system \
     $(oc get installplan -n trustee-operator-system -o jsonpath='{.items[0].metadata.name}') \
     --type merge -p '{"spec":{"approved":true}}'
   oc get csv -n trustee-operator-system                 # wait for trustee-operator.v1.3.0 Succeeded
   ```

2. Check the `TrusteeConfig` CRD is there:
   ```bash
   oc get crd trusteeconfigs.confidentialcontainers.org
   ```

3. Create the `TrusteeConfig`:
   ```bash
   oc apply -f trusteeconfig.yaml
   oc get trusteeconfig trusteeconfig -n trustee-operator-system -o jsonpath='{.status}{"\n"}'
   ```

4. Check what the operator generated. All names start with the `TrusteeConfig` name:
   ```bash
   oc get kbsconfig,cm,secret,deploy,svc,pod -n trustee-operator-system
   ```

   | Object | Name |
   |---|---|
   | KbsConfig and its ConfigMap | `trusteeconfig-kbs-config` |
   | Admin key (ed25519, generated) | Secret `trusteeconfig-auth-secret` |
   | Resource policy | ConfigMap `trusteeconfig-resource-policy` |
   | Attestation policies | ConfigMaps `trusteeconfig-attestation-policy-cpu`, `-gpu` |
   | Reference values | ConfigMap `trusteeconfig-rvps-reference-values` |
   | Sample secret for workloads | Secret `attestation-status` |
   | KBS | Deployment `trustee-deployment` (pods labelled `app: kbs`), Service `kbs-service` on 8080 |

5. Check KBS answers. A handshake request returns a nonce without needing a confidential VM:
   ```bash
   oc -n trustee-operator-system port-forward svc/kbs-service 8080:8080 >/dev/null &
   curl -s -X POST localhost:8080/kbs/v0/auth -H 'content-type: application/json' \
     -d '{"version":"0.4.0","tee":"snp","extra-params":""}'
   # expected: {"nonce":"...","extra-params":""}
   curl -s localhost:8080/metrics | grep kbs_build_info
   ```
   Identify the release by the operator version and the KBS image digest, not `kbs_build_info`: its `version` label is always `0.1.0`.

6. Optional, for testing: start the in-cluster client pod.
   ```bash
   oc apply -f kbs-client.yaml
   oc wait -n trustee-operator-system --for=condition=Ready pod/kbs-client
   ```

## Customising

`TrusteeConfig` regenerates the `KbsConfig`, but keeps these fields if you set them on `trusteeconfig-kbs-config`:

- `KbsDeploymentSpec.replicas`: number of KBS pods. Read the HA findings in [chaos-testing](../chaos-testing/README.md) first: sessions are held per pod, and the operator resets `sessionAffinity` on `kbs-service`.
- `KbsEnvVars`, `kbsSecretResources` (extra secrets KBS can release), `kbsLocalCertCacheSpec` (pre-staged VCEK certificates for disconnected clusters), `ibmSEConfigSpec`.

Example, two replicas:
```bash
oc patch kbsconfig trusteeconfig-kbs-config -n trustee-operator-system --type merge \
  -p '{"spec":{"KbsDeploymentSpec":{"replicas":2}}}'
```

The generated `trusteeconfig-kbs-config` ConfigMap is created once and then only has its TLS settings merged on later reconciles, so other edits to `kbs-config.toml` survive. Restart the KBS pods to pick them up.

## Next

- Monitoring: [monitoring](../monitoring/README.md) (PodMonitor, PrometheusRule, alert tests)
- HA and chaos tests: [chaos-testing](../chaos-testing/README.md)

## Notes

- The profile cannot be changed in place. To move from Permissive to Restricted, delete and recreate the `TrusteeConfig`. Restricted serves HTTPS and needs `httpsSpec.tlsSecretName`.
- The `channel: stable` and package name `trustee-operator` match earlier Red Hat Trustee releases. If the install plan does not appear, check the package and channels with `oc get packagemanifest trustee-operator -n openshift-marketplace -o jsonpath='{.status.channels[*].name}'`.
- Disconnected clusters also need the operator and KBS images mirrored; see the disconnected notes in [coco/README.md](../../README.md).
