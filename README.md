# runtime-conditions-crd
Kubernetes CRDs for Runtime Conditions, in the `runtimeconditions.io/v1alpha1` group:

| Kind | What it holds | Who writes it |
| --- | --- | --- |
| `RuntimeConditionsProfile` (`rcp`) | A Runtime Conditions Profile: what one workload needs at runtime. | Whoever deploys the workload, e.g. a CI pipeline. |
| `Fulfillment` (`rcf`) | A report of which resources fulfill one Condition of a profile in one environment. | Platform adapters, next to the resources they create. |

Requires Kubernetes 1.33 or later.

## Fulfillment

An adapter that creates resources for a Condition, such as a database, a
Secret or a network policy, also creates a `Fulfillment` that lists them:

```yaml
apiVersion: runtimeconditions.io/v1alpha1
kind: Fulfillment
metadata:
  name: request-coordinator-available-stock-capability-dev
spec:
  profileName: request-coordinator
  condition: available-stock-capability
  environment: dev
  resources:
    - kind: CiliumNetworkPolicy
      provider: kubernetes
      reference: applications/request-coordinator-egress
      automation:
        tool: kratix
        reference: cnp-promise
```

- A Fulfillment refers to the profile named `profileName` in `profileNamespace`
  (default: the Fulfillment's own namespace) in the same cluster.
- `condition` is the Condition's name, copied exactly. Only named Conditions can
  be reported; never use a generated or position-based name.
- `environment` is a free-form label the adapter chooses, e.g. `dev` or
  `production`. Readers compare it as an exact string.
- Several adapters can report on the same Condition, each with its own
  `Fulfillment`. Give each one a unique name, e.g.
  `<profile>-<condition>-<environment>-<adapter>`, shortened if it is too long.
- Readers can filter on the server with field selectors on `spec.profileName`,
  `spec.condition` and `spec.environment`, e.g.
  `kubectl get rcf --field-selector spec.profileName=request-coordinator`.
- A Fulfillment in another namespace than its profile is a claim the profile's
  owners did not make. Limit who can create Fulfillments with RBAC.
- An adapter can set an owner reference on the `Fulfillment` to the resource it
  created, so Kubernetes deletes the report together with the resource. The
  owner must be in the same namespace or be cluster-scoped.
- `reference` points at a resource. Never put secret values in a `Fulfillment`.
- Readers, such as the Backstage plugin, only read Fulfillments. A Condition
  with no `Fulfillment` is shown as not fulfilled; fulfillment is never inferred.

See `config/samples/` for a profile and a matching `Fulfillment`.

## Install

```sh
helm install runtime-conditions-crd oci://ghcr.io/runtimeconditions/charts/runtime-conditions-crd
```

Helm installs the CRDs in `crds/` only when a release is first installed
(`helm install`, or `helm upgrade --install` of a new release). It never installs
or updates them on an upgrade, so after upgrading the chart, apply the CRDs
yourself:

```sh
helm show crds oci://ghcr.io/runtimeconditions/charts/runtime-conditions-crd --version <version> \
  | kubectl apply --server-side --force-conflicts -f -
```

## Profile limits

The profile CRD retains URI-scheme validation,
uniqueness checks, optional condition names, and default atomic list behavior.
Condition-name uniqueness uses a single-pass CEL map check to stay within the
runtime validation budget at the supported size limit. The following limits
also bound the estimated cost of the CEL validation rules:

| Field | Maximum |
| --- | ---: |
| Extensions per profile | 64 |
| Characters per extension URI | 2,048 |
| Conditions per profile | 256 |
| Characters per condition name | 128 |

## Development

After editing the Go schema, regenerate with `make manifests generate`.

Run `make helm-chart` before `helm lint charts/runtime-conditions-crd` or
`helm package charts/runtime-conditions-crd`. Chart version `0.1.1` includes
the bounded CRD schema; `0.2.0` adds the `Fulfillment` CRD.

Run `make test-admission` with `KUBECONFIG` selecting a test or management cluster,
or run `python3 tests/test_crd_admission.py --context <context>` explicitly.
For each CRD, the test first dry-runs it under its real name, then installs a uniquely named test CRD,
checks positive and negative profile and Fulfillment fixtures, including every size boundary,
using server-side dry runs, and deletes the test CRD. It also creates two
Fulfillments in the temporary CRD to check the field selectors; they are deleted
with it. The selected identity needs CRD create/delete permissions and
permission to create objects of the temporary CRD.
