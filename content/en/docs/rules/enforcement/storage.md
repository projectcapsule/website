---
title: Storage
weight: 6
description: >
  Restrict storage class references and control PersistentVolume access through namespace rules.
---

Storage enforcement is configured under `spec.rules[].enforce.storage`.
Use [class policies](#classes) to restrict StorageClass, VolumeAttributesClass,
and VolumeSnapshotClass references independently in each namespace profile.
[Storage mutations](/docs/rules/mutate/storage/) supply or replace class names
before enforcement. Rules-based class policies are unreleased and require the
corresponding development controller and CRDs.
[Persistent Volumes](#persistent-volumes) covers default Tenant isolation and
[additional volume access](#volumes) for PVs without a Tenant label.

Rules use the shared [namespace selection](/docs/tenants/rules/),
[audiences](/docs/operating/concepts/audiences/),
[conditions](/docs/rules/#enforcement-conditions), and
[actions and order](/docs/rules/enforcement/#action).
See [Reference](#reference) for a complete Tenant example.



## Rule Composition

### Actions and order

The `storage.volumes` rules below use ordered action evaluation for
additional access to PVs without a Tenant label:

| Action | Effect on additional access |
|---|---|
| `allow` | Grants access when the selector, audience, namespace selection, and all conditions match. |
| `deny` | Rejects the exception when it is the last matching allow/deny rule. This is the default action. |
| `audit` | Emits a Kubernetes event for a match; never grants access. |

The last matching `allow` or `deny` wins. If none grants access, the existing
missing-Tenant-label rejection remains. An audit-only rule therefore does not
permit an unlabeled PV. Other applicable admission checks must still pass after
a storage rule allows access.

Same-Tenant volume access remains available without these rules. A matching
rule cannot authorize another Tenant's labeled PV or a PV whose Tenant label
has an empty value. See [Ownership and label protection](#ownership-and-label-protection).

### Admission scope and limits

<span id="admission-scope"></span>

- Checks apply to PVC creation and updates of an unbound PVC with an explicit
  `spec.volumeName`, including the PATCH that sets it during a restore.
- The referenced PV must exist. A PV being deleted cannot receive an additional
  grant.
- PVCs without `spec.volumeName` do not use these additional rules. They do not
  change dynamic provisioning or how Kubernetes selects a PV.
- Already-bound PVC updates keep their existing behavior. These rules do not
  reauthorize or revoke an established binding.
- The grant authorizes the PVC admission request. It does not rewrite the PV's
  `claimRef`, restore labels, move data, or complete binding. RBAC, StorageClass
  restrictions, other admission policies, and Kubernetes binding requirements
  continue to apply.

PVC selector mutation runs only on creation. All updates preserve the existing
selector, including updates while the claim is still Pending. The PV ownership
check still applies when an unbound PVC is updated to reference a volume. See
[PVC selectors and dynamic provisioning](#pvc-selectors-and-dynamic-provisioning).

## Classes

Each class family has its own list of matchers. No `storage.targets` list is
needed: the family identifies the reference being checked.

| Field under `enforce.storage` | Class resource | Reference |
|---|---|---|
| `classes.storage` | `storage.k8s.io/v1` StorageClass | PVC `spec.storageClassName` and the legacy `volume.beta.kubernetes.io/storage-class` annotation. |
| `classes.attributes` | VolumeAttributesClass in a served `storage.k8s.io/v1` or `v1beta1` API | PVC `spec.volumeAttributesClassName`. |
| `classes.snapshot` | `snapshot.storage.k8s.io/v1` VolumeSnapshotClass | VolumeSnapshot `spec.volumeSnapshotClassName`. |

StorageClass and VolumeAttributesClass policies also check references in
StatefulSet claim templates and generic ephemeral volume claim templates in
Pods and native Pod controllers, including CronJobs. These checks use the
identity submitting or updating the workload. Controller updates and scale-ups,
including `/scale`, recheck unchanged claim templates because they can create new
claims. Conditions on `/scale` see the parent workload with the requested replica
count; reductions through `/scale` skip these checks. The resulting PVCs are
checked separately under the identity of their controller, so audience-scoped
policies must also be
enforced at workload admission. Enforcement does not change class names in templates.

A main-resource update that only changes `spec.replicas` from a positive count to
zero, or `spec.suspend` from false to true, skips class checks when the rest
of the workload spec is unchanged. Template changes bundled with shutdown and
later starts or resumes are checked against the current namespace profile.
Other applicable policies and native API validation still run during a stop.

### Class matching

The same matcher is used by workload, ingress, device, and storage class rules:

| Field | Meaning |
|---|---|
| `exact` | Match one of the listed class names. |
| `exp` | Match the name with a regular expression. Use `^` and `$` to match the entire name. |
| `negate` | Invert the combined exact/exp name match. Requires a name criterion and does not invert the selector. |
| `selector` | A Kubernetes label selector on the referenced class object. |

Entries are alternatives, and the name and selector criteria within an entry
are alternatives too. `exact: [gold]` together with a selector accepts `gold`
even if its labels do not match. Requirements within a selector are combined.

An omitted or `null` selector supplies no label criterion; `selector: {}`
explicitly matches every existing class. Class selectors do not inspect the PVC,
snapshot, or namespace labels. Administrators must control the class labels
used by a policy. Name matches do not require a class lookup. If selector
enforcement needs a class that is missing or cannot be read, admission fails.
An audit-only selector does not grant access to an unresolved class.

Each family allows at most 64 entries, each exact-name list at most 64 names,
and each expression at most 4096 characters. Empty matchers and explicit empty
class lists are invalid. Omit a family to impose no restriction for it.

### Class actions and order

| Action | Effect on each referenced class |
|---|---|
| `allow` | Establish an allow-list. A reference without a matching allow/deny decision is rejected when an applicable allow-list exists. |
| `deny` (default) | Reject a matching reference. A later matching allow can override this decision. |
| `audit` | Emit `NamespaceRuleAudit` events for matches; never grant access or satisfy an allow-list. Dry runs emit no events. |

The last matching allow or deny wins for each class reference. All applicable
class families and other admission policies must pass independently. Namespace
selection, audiences, and enforcement conditions use the shared rules behavior.
Keep conditions that inspect the `volume` variable in a separate PV access rule;
class checks see `volume: null`.

### StorageClasses {#storageclasses}

Allow a namespace profile to use `gold` or a class labeled `tier: customer`:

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
      enforce:
        action: allow
        storage:
          classes:
            storage:
              - exact: [gold]
              - selector:
                  matchLabels:
                    tier: customer
```

In a selected namespace, a PVC naming `gold` is allowed. A PVC naming `bronze`
whose class lacks that label is denied. Namespaces without the profile label
receive no restriction from this rule; other Tenants use their own profiles.
Protect profile labels when tenant users must not change their assigned policy.

On a PVC, a non-empty class reference is checked on creation and when it changes. This
includes a late Kubernetes assignment from an omitted class to a named class.
Both the native field and a distinct non-empty legacy annotation must pass.
Metadata, status, resize, and other writes that retain the reference do not
reauthorize it. Policy changes do not revoke an existing binding.

An explicit `storageClassName: ""` opts out of provisioning and has no class to
match. An explicit empty legacy class annotation also opts out. An omitted or
`null` field with no annotation is unresolved: an applicable allow or deny class
rule rejects it rather than allowing a controller to choose an unchecked class
later. Use a [StorageClass mutation](/docs/rules/mutate/storage/#storageclass)
or supply a class. Native defaults already present at admission are checked.
Audit-only rules report unresolved references without requiring a class.

Existing `Tenant.spec.storageClasses` restrictions remain an additional
Tenant-wide boundary. An allow rule does not override them. Available classes
are determined by the namespace profile, not a new Tenant-wide availability list.

### VolumeAttributesClasses {#volumeattributesclasses}

Use `classes.attributes` for attributes class references:

```yaml
rules:
  - enforce:
      action: allow
      storage:
        classes:
          attributes:
            - exact: [fast, balanced]
            - selector:
                matchLabels:
                  tier: customer
```

Omitted, `null`, and empty names are not checked. On PVC update, new requested
names are checked; restoring `status.currentVolumeAttributesClassName` cancels
a modification and does not request a new class. PVC metadata, status, resize, and
unchanged references are skipped. Controller templates are rechecked on updates
and scale-ups as described above. The served VolumeAttributesClass API and a
CSI driver supporting volume modification must be available to use this feature.

### VolumeSnapshotClasses {#volumesnapshotclasses}

Use `classes.snapshot` for snapshot class references:

```yaml
rules:
  - enforce:
      action: allow
      storage:
        classes:
          snapshot:
            - exact: [daily-backups]
```

Install the CSI snapshot APIs and controller separately. Main-resource creation
and class changes are checked. A dynamic snapshot needs a non-empty class when
an allow or deny class rule applies: the snapshot controller's later default
cannot substitute for a class checked under the requesting identity. A
[snapshot class mutation](/docs/rules/mutate/storage/#snapshot-class) can supply it.

A snapshot naming `spec.source.volumeSnapshotContentName` may
omit a class. Group snapshot members may omit it only for policies without an
audience or enforcement conditions, which also cover a subsequent controller
class assignment. Already-classless updates have the same exception. A supplied
class is still checked. Audit-only rules report missing dynamic classes without
making them mandatory.

## Persistent Volumes

Capsule isolates PersistentVolumes (PVs) between Tenants by default. Storage rules
let administrators grant additional access to selected PVs that do not yet carry
Capsule's Tenant ownership label. Configure these additional grants under
`spec.rules[].enforce.storage.volumes`.

This supports workflows that patch a destination PersistentVolumeClaim (PVC)
before changing the restored PV's claim reference from a temporary claim to the
destination claim. The [default isolation](#default-persistentvolume-isolation)
described below continues to apply.

### Default PersistentVolume isolation

Tenant owners can create PVCs using the
[StorageClasses available to their Tenant](/docs/tenants/enforcement/#storageclasses).
When a PV's `spec.claimRef` points to a PVC in a Tenant namespace, Capsule's PV
controller labels the volume with `capsule.clastix.io/tenant: <tenant-name>`.
The controller resolves the Tenant from the claim's namespace; PVs themselves
are cluster-scoped. This behavior does not require any `storage.volumes` rules.

For example, a PV claimed in `solar-production`, a namespace belonging to the
`solar` Tenant, has the following relevant fields. This is an excerpt of the
existing PV, not a complete volume definition:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: solar-data
  labels:
    capsule.clastix.io/tenant: solar
spec:
  storageClassName: standard
  persistentVolumeReclaimPolicy: Retain
  claimRef:
    apiVersion: v1
    kind: PersistentVolumeClaim
    namespace: solar-production
    name: data
```

#### Reusing retained volumes

What happens after a PVC is deleted depends on the PV's reclaim policy. With
`Retain`, the volume and its data remain for manual reclamation; it is not
automatically ready for another claim. Follow the
[Kubernetes reclamation procedure](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#reclaiming)
before reusing the storage.

Once the PV is available for reuse, Capsule permits claims from namespaces
belonging to `solar` to reference it. Kubernetes must still be able to bind the
claim: the requested capacity, access modes, StorageClass, and other binding
requirements must be satisfied. Deleting the old PVC does not remove the PV's
Tenant label or authorize a different Tenant to use it.

A claim from `green-energy`, a namespace belonging to another Tenant named
`green`, cannot reference `solar-data`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
  namespace: green-energy
spec:
  storageClassName: standard
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 3Gi
  volumeName: solar-data
```

Capsule rejects that request with a cross-Tenant mount error:

```text
admission webhook "pvc.validating.projectcapsule.dev" denied the request: Preventing a cross-tenant mount for PersistentVolume solar-data
```

#### PVC selectors and dynamic provisioning

On PVC creation, Capsule adds the owning Tenant requirement to an existing
`spec.selector`, or creates a selector when `spec.volumeName` is set. It preserves
unrelated selector requirements and replaces conflicting requirements for
`capsule.clastix.io/tenant` with the correct Tenant value.

A new PVC with neither `spec.selector` nor `spec.volumeName` receives no Tenant
selector, preserving dynamic provisioning. On update, Capsule leaves the
selector unchanged, even while the PVC is Pending: Kubernetes treats the
selector as immutable after creation. This allows a restore component to set
`spec.volumeName` without Capsule adding a selector change that Kubernetes
would reject.

For an explicit `spec.volumeName`, Capsule also checks the referenced PV's
Tenant label during PVC admission. A PV labeled for the same Tenant passes this
ownership check; another Tenant's PV is rejected. Without an additional grant,
a PV with no Tenant label is also rejected. The rules below extend this last
case while retaining the default ownership checks.

### Additional volume access {#volumes}

Each entry in `storage.volumes` has a required Kubernetes label `selector` and an
optional `name` for admission and audit messages. The selector matches labels on
the PV named by the PVC's `spec.volumeName`.

```yaml
rules:
  - namespaceSelector:
      matchLabels:
        storage-profile: shared-imports
    enforce:
      action: allow
      storage:
        volumes:
          - name: approved-imports
            selector:
              matchLabels:
                storage.example.com/pool: imports
              matchExpressions:
                - key: storage.example.com/quarantined
                  operator: DoesNotExist
```

Place this `rules` block under `Tenant.spec`. It grants additional access to PVs
with the `imports` pool label and no quarantine label, only from selected
namespaces. Without an audience, the rule applies to every caller in that scope.

- All requirements in one selector must match. Entries in `volumes` are
  alternatives: any matching entry matches that enforcement rule.
- `selector: {}` explicitly matches every eligible PV, including a PV with no
  labels. Use conditions and an audience to scope a restore exception.
- Omitting `selector`, or setting it to `null`, is invalid. An omitted or empty
  `volumes` list grants no additional access.
- A rule supports at most 64 volume entries. Optional names must be unique
  within the list and use DNS labels of up to 63 characters.

#### Ownership and label protection

Capsule checks the PV's `capsule.clastix.io/tenant` label before evaluating any
additional grant:

| PV ownership label | Volume access decision |
|---|---|
| Matches the destination Tenant | Existing access is retained, even if no storage rule matches or a storage rule says `deny`. |
| Names another Tenant | Denied; no selector or CEL condition can override ownership. |
| Key exists with an empty value | Denied; this is not treated as an absent label. |
| Key is absent | Requires an applicable matching `allow` rule. |

**Selectors only read PV labels.** They never add, remove, or overwrite PV labels,
and are never copied into `PVC.spec.selector`. Labels supplied on the PVC cannot
satisfy a PV selector. Capsule's existing PVC Tenant selector enforcement remains
in place.

Labels used for authorization must be controlled by administrators or trusted
storage components. Tenant actors must not receive RBAC permissions to edit PVs
or the rules granting access. A name prefix or a label alone does not establish
Tenant ownership.

#### Conditions

Use `enforce.conditions` to inspect both the PVC being admitted and the referenced
PV. There is no separate conditions field on a volume entry.

| CEL variable | Value during additional volume access evaluation |
|---|---|
| `object` | The incoming PVC, including its destination namespace and `spec.volumeName`. |
| `request` | Admission metadata, including operation and authenticated caller. |
| `volume` | A read-only snapshot of the existing PV referenced by `spec.volumeName`. |

Check optional fields with `has(...)`, for example
`volume != null && has(volume.spec.claimRef)`. Outside additional volume access
evaluation, `volume` is `null`, including in metadata conditions on a PVC. Keep
conditions that depend on `volume` in a separate storage enforcement block when
other policies need independent conditions.

All conditions must be true. A false condition skips the enforcement block; it
does not grant access. Evaluation errors reject admission unless another
condition in that block is false, following the normal
[condition evaluation rules](/docs/rules/#evaluation).

## Reference

### Restore through a temporary namespace

For a restore workflow using temporary claims in `openshift-adp`, the destination
PVC may need to reference a PV whose `claimRef` still names a temporary claim.
PVs are cluster-scoped; the namespace in `spec.claimRef` belongs to that PVC.
If that PV has no Tenant label, the default Capsule ownership check rejects the
PVC patch. An additional storage rule can authorize this handoff without
relaxing access to another Tenant's labeled PVs.

The following Tenant grants the exception in namespaces labeled
`storage-profile: restore`. It allows service accounts from `openshift-adp` to
update a PVC only when the PV's temporary claim is in that namespace and its
name starts with the destination namespace followed by `-`.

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
          storage-profile: restore
      audience:
        - kind: Group
          name: system:serviceaccounts:openshift-adp
      enforce:
        action: allow
        conditions:
          - name: restore-handoff
            expression: >-
              request.operation == 'UPDATE' &&
              volume != null &&
              has(volume.spec.claimRef) &&
              volume.spec.claimRef.namespace == 'openshift-adp' &&
              volume.spec.claimRef.name.startsWith(object.metadata.namespace + '-')
        storage:
          volumes:
            - name: temporary-restore-volume
              selector: {}
```

Replace the owner, staging namespace, and claim naming condition with values
from your restore workflow. This example grants the audience to **all service
accounts in `openshift-adp`**. To scope it to one restoring component, use an
audience with `kind: ServiceAccount` and its full
`system:serviceaccount:<namespace>:<name>` username. Match the identity making
the PVC patch, which may differ from the user who submitted a NonAdminRestore.

The prefix check is a naming convention, not proof of ownership. The trusted
restore component remains responsible for handing the correct volume to the
destination claim. Use the actual temporary claim naming scheme; Capsule does
not derive it from a NonAdminRestore object.

If the temporary PV carries an administrator-controlled pool label, replace
`selector: {}` with a `matchLabels` selector to narrow the grant further. Capsule
does not add that label on your behalf.

After the PVC patch is admitted, the restore component can finish the PV
handoff. Capsule's existing PV labeling behavior still applies when the claim
reference points to a Tenant namespace. The rule itself does not change labels
or claim references.

| Request or PV state | Result with this example |
|---|---|
| Trusted restore caller, selected namespace, matching temporary claim, no Tenant label | Additional access is allowed. |
| Tenant owner without the restore audience | No additional access. |
| Namespace without `storage-profile: restore` | No additional access. |
| PVC creation rather than update | No additional access; the condition requires `UPDATE`. |
| Missing claim reference or a different temporary namespace/name prefix | No additional access. |
| PV labeled for another Tenant | Denied regardless of the rule. |
| PV already labeled for `solar` | Existing access is retained; other checks still apply. |
