---
title: Storage
weight: 4
description: >
  Default or replace storage class references in PVCs and dynamic snapshots.
---

Configure storage mutations under `spec.rules[].mutate[].storage.classes`.
These class APIs are unreleased and require the corresponding development
controller and CRDs. They use the same family names as
[storage enforcement](/docs/rules/enforcement/storage/#classes): enforcement
contains matcher lists; mutation contains class name strings.

## Classes

| Field under `storage.classes` | Resource | Assigned field |
|---|---|---|
| `storage` | PersistentVolumeClaim | `spec.storageClassName` |
| `attributes` | PersistentVolumeClaim | `spec.volumeAttributesClassName` |
| `snapshot` | Dynamic `snapshot.storage.k8s.io/v1` VolumeSnapshot | `spec.volumeSnapshotClassName` |

Mutations apply only on main-resource `CREATE`. They do not rewrite existing
claims, snapshots, or embedded PVC templates. Supply template class references
explicitly when the submitting request is subject to class enforcement.
No target list is needed. Each field selects its corresponding native resource.

Use [namespace selection](/docs/tenants/rules/) for different profiles within a
Tenant, [audiences](/docs/rules/#audience) for requesting subjects, and
[mutation conditions](/docs/rules/#mutation-conditions) for individual requests.
The result must still pass namespace class rules, legacy Tenant restrictions,
and native API validation. Mutation does not create a class, install a CSI
driver, authorize a PV, or grant access to another Tenant's data.

### StorageClass

This profile sets `gold` for new PVCs and permits only that class. `replace`
explicitly overrides a submitted class or a Kubernetes default:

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
    - namespaceSelector:
        matchLabels:
          storage-profile: customer
      mutate:
        - action: replace
          storage:
            classes:
              storage: gold
      enforce:
        action: allow
        storage:
          classes:
            storage:
              - exact: [gold]
```

A PVC created in a selected namespace receives `spec.storageClassName: gold`.
Namespaces without that profile label and namespaces in other Tenants receive
no default from this rule. Provision the StorageClass and its storage backend
separately.

#### Merge and replace

| Incoming class | `merge` (default) | `replace` |
|---|---|---|
| Omitted or `null` | Set the configured class. | Set the configured class. |
| Explicit non-empty name | Preserve it. | Set the configured class. |
| Native Kubernetes default already present | Preserve it. | Set the configured class. |
| Explicit empty string | Preserve it, including a PVC's opt-out of provisioning. | Set the configured class. |

For StorageClass, merge also preserves an existing legacy
`volume.beta.kubernetes.io/storage-class` annotation, including an empty value.
Replace updates that annotation to the assigned name when it already exists;
it does not add the annotation.

Capsule sees the class after native defaulting and cannot infer whether that
name was explicitly submitted. Use `replace` when the namespace class must take
precedence over the cluster default. With `merge`, a preserved native default
may fail the allow-list in the selected namespace.

#### Legacy Tenant defaults

In a namespace profile containing a `mutate[].storage.classes.storage`
assignment that applies to the requesting audience, the rules own StorageClass
defaulting and the legacy `Tenant.spec.storageClasses.default` is not applied.
This precedence is based on the configured profile, including when an entry's
condition is false; it makes defaults independent of webhook order. Namespaces
without such an assignment retain legacy defaulting behavior.

The legacy `Tenant.spec.storageClasses` allow-list remains an independent
restriction in both cases. A rule assigning a forbidden class is denied.

### Attributes class

To fill only missing VolumeAttributesClass references:

```yaml
rules:
  - mutate:
      - storage:
          classes:
            attributes: balanced
```

An existing name or explicit empty string is retained. Use `action: replace`
to overwrite it on creation. PVC updates requesting another attributes class
are subject to enforcement but do not run these mutations.

### Snapshot class

Set a class for dynamic snapshots created from PVCs:

```yaml
rules:
  - mutate:
      - action: replace
        storage:
          classes:
            snapshot: daily-backups
```

Snapshots with `spec.source.volumeSnapshotContentName` and
snapshots owned by a VolumeGroupSnapshot are skipped. This preserves the class
selection of the source or group snapshot controller. Install the snapshot APIs,
controller, and a compatible CSI driver separately. An empty snapshot class is
still subject to native validation and snapshot enforcement; it is not a PVC
provisioning opt-out.

### Order, templates, and conditions

Entries run in effective rule order. The first matching merge fills a missing
field; later merges preserve it, and a later replace can override it. A single
entry may set both PVC class fields. Conditions on a following entry see both
assignments from the preceding entry.

Class name strings support Tenant and Namespace templates, for example:

```yaml
mutate:
  - storage:
      classes:
        storage: '{{ .tenant.metadata.name }}-gold'
        attributes: balanced
```

Names must render to valid native class names. Template source strings allow
up to 4096 characters. Omitted or `null` names supply no assignment; configured
empty strings are invalid. An entry must supply at least one mutation property.
Rule and namespace label changes affect subsequent creations; they do not
reconcile stored class references.
