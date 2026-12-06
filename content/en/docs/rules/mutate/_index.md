---
title: Mutate
weight: 2
description: >
  Set resource properties during admission with typed mutations
---

Use `spec.rules[].mutate` to set resource properties during admission. It is an
ordered list of entries, each with an optional `action` and a typed resource
block. [`ingress.classes`](/docs/rules/mutate/ingress/#classes) defaults or replaces
class references on Ingress and Gateway creation and updates.
[`ingress.listenerSets.parentRef`](/docs/rules/mutate/ingress/#listenersets) supplies
Gateway references on ListenerSet creation and updates. `workloads` applies to Pods on creation;
[`security.readOnlyRootFilesystem`](/docs/rules/mutate/workloads/#read-only-root-filesystem)
and [`registries.imagePullPolicy`](/docs/rules/mutate/workloads/#image-pull-policy)
also apply to newly added ephemeral containers.
[Mutation targets](/docs/rules/mutate/workloads/#targets) select compatible Pod
locations, with `pod` including all container groups.

`mutate` and [`enforce`](/docs/rules/enforcement/) are sibling keys. Mutation
changes the resource; enforcement validates the result. Either can be used alone,
and mutated values remain subject to applicable enforcement policies.

[Storage class mutations](/docs/rules/mutate/storage/) set PVC and dynamic snapshot
class names on creation.

[DeviceClass defaults](/docs/rules/mutate/devices/) fill missing class names on
ResourceClaim and ResourceClaimTemplate creation in selected namespaces.

See [Order and scope](/docs/rules/#order-and-scope) for the admission sequence
and [Conditions](/docs/rules/#mutation-conditions) for conditional mutations.

## Classes

The rules-based class APIs are unreleased and require the matching development
controller and CRDs. Each family uses matcher lists in its enforcement
`classes` group and class name strings in its mutation `classes` group:

| Field under `mutate[]` | Resource | Operations | Actions |
|---|---|---|---|
| [`workloads.classes.priority`](/docs/rules/mutate/workloads/#priority-class) | Pod | `CREATE` | `merge`, `replace` |
| [`workloads.classes.runtime`](/docs/rules/mutate/workloads/#runtime-class) | Pod | `CREATE` | `merge`, `replace` |
| [`ingress.classes.ingress`](/docs/rules/mutate/ingress/#classes) | Ingress | `CREATE`, `UPDATE` | `merge`, `replace` |
| [`ingress.classes.gateway`](/docs/rules/mutate/ingress/#classes) | Gateway | `CREATE`, `UPDATE` | `merge`, `replace` |
| [`devices.classes.device`](/docs/rules/mutate/devices/#classes) | ResourceClaim, ResourceClaimTemplate | `CREATE` | `merge` only |
| [`storage.classes.storage`](/docs/rules/mutate/storage/#storageclass) | PersistentVolumeClaim | `CREATE` | `merge`, `replace` |
| [`storage.classes.attributes`](/docs/rules/mutate/storage/#attributes-class) | PersistentVolumeClaim | `CREATE` | `merge`, `replace` |
| [`storage.classes.snapshot`](/docs/rules/mutate/storage/#snapshot-class) | Dynamic VolumeSnapshot | `CREATE` | `merge`, `replace` |

These operations refer to main resources. Workload class mutations apply to new
Pods, including those created by controllers, and leave stored Pod templates
unchanged. Each family documents its handling of omitted, empty, and native
default values. In particular, merge preserves an already assigned native
PriorityClass or IngressClass, and an explicit empty PVC StorageClass remains
an opt-out of dynamic provisioning.

### Legacy Tenant defaults {#legacy-tenant-defaults}

A namespace profile containing a class mutation for the requesting audience
owns defaulting for that family. The corresponding legacy Tenant default is
not applied, regardless of webhook order:

| Namespace mutation | Legacy default it takes precedence over |
|---|---|
| `workloads.classes.priority` | `spec.priorityClasses.default` |
| `workloads.classes.runtime` | `spec.runtimeClasses.default` |
| `ingress.classes.ingress` | `spec.ingressOptions.allowedClasses.default` |
| `ingress.classes.gateway` | `spec.gatewayOptions.allowedClasses.default` |
| `storage.classes.storage` | `spec.storageClasses.default` |

This uses the effective namespace profile and audience, including when a
configured mutation's condition is false. A false condition skips its mutation;
it does not restore the legacy default. A rule excluded by namespace selection
or audience does not suppress that default. Families are independent: a
PriorityClass mutation does not disable a legacy RuntimeClass default.
Namespaces without a matching class mutation retain legacy defaulting.

This precedence applies on Pod and PVC creation, and on Ingress and Gateway
creation and updates. Legacy allow-lists still restrict the result alongside
namespace enforcement. A class mutation cannot grant access to a forbidden
class. To replace a native Kubernetes default as well, use `action: replace`.

## Action

Each `mutate` entry supports an `action` field:

| Action | Behavior |
|---|---|
| `merge` (default) | Apply supplied values while retaining unrelated settings. Map keys are set, list entries are added or updated, and affinity restrictions are combined according to the property's rules. |
| `replace` | Replace each supplied property in full. Other properties remain unchanged. |

The action applies to every property in that entry. Use separate entries when
properties need different actions:

```yaml
apiVersion: capsule.clastix.io/v1beta2
kind: Tenant
metadata:
  name: solar
spec:
  owners:
    - kind: User
      name: solar-owner
  rules:
    - mutate:
        - action: merge
          workloads:
            placement:
              nodeSelector:
                kubernetes.io/os: linux
        - action: replace
          workloads:
            placement:
              tolerations:
                - key: infrastructure.example.com/dedicated
                  operator: Equal
                  value: shared
                  effect: NoSchedule
```

This retains other node-selector keys, but replaces the entire tolerations list.
Other admission controllers can subsequently add tolerations.

Replacement happens at the supplied property's boundary. For example,
`placement.nodeSelector` is replaced as one map and `placement.affinity` as one object, including
all its branches. The [placement reference](/docs/rules/mutate/workloads/#placement)
explains which list entries match during a merge and how required affinity is
combined. Scalar settings such as `security.hostUsers`, `security.readOnlyRootFilesystem`, and
[`registries.imagePullPolicy`](/docs/rules/mutate/workloads/#image-pull-policy)
overwrite selected values with either action.
[`classes.priority`](/docs/rules/mutate/workloads/#priority-class) is assigned by
merge only when the Pod has no class at admission, and by replace always.
A native global default already present is retained by merge.
[Ingress and Gateway class names](/docs/rules/mutate/ingress/#class-merge-and-replace)
are scalar defaults: merge preserves a non-empty class, while replace sets the
configured name on every matching write.
[ListenerSet parent references](/docs/rules/mutate/ingress/#merge-and-replace) are
applied as complete references: merge fills only an absent or null reference,
while replace replaces it in full.
[DeviceClass defaults](/docs/rules/mutate/devices/#merge-behavior-and-order) support
only merge: they fill missing class names and preserve every explicit name.

### Omitted and empty values

| Value in the mutation | Effect |
|---|---|
| Property omitted or `null` | Leave the existing property unchanged with either action. |
| Empty `placement.nodeSelector`, `placement.tolerations`, `placement.topologySpreadConstraints`, `placement.affinity`, or `registries.imagePullSecrets` with `replace` | Clear that property. |
| Empty `placement: {}`, `security: {}`, `registries: {}`, `classes: {}`, `ingress: {}`, `ingress.listenerSets: {}`, or `devices: {}` | Supply no changes; another mutation property must be supplied. |
| Empty `ingress.listenerSets.parentRef: {}` | Invalid: `name` is required. |
| Empty class assignment such as `ingress.classes.ingress: ""` or `storage.classes.storage: ""` | Invalid: supply a non-empty class name. The family selects the resource; no class target list is needed. |
| `security.hostUsers: false` or `security.readOnlyRootFilesystem: false` | Set an explicit Boolean value; `false` is not an omission. |

For example, this clears node selectors and affinity while retaining tolerations
and topology-spread constraints:

```yaml
apiVersion: capsule.clastix.io/v1beta2
kind: Tenant
metadata:
  name: solar
spec:
  owners:
    - kind: User
      name: solar-owner
  rules:
    - mutate:
        - action: replace
          workloads:
            placement:
              nodeSelector: {}
              affinity: {}
```
