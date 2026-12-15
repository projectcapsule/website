---
title: What's New ✨
description: >
  Preview the features and upgrade changes coming in Capsule 0.16.0.
weight: 1
layout: whats-new
outputs:
  - HTML
  - RSS
  - markdown
---

Capsule **0.16.0 is upcoming**. This release completes class support in namespace
rules, adds replication health checks and resource-watch triggers, and separates
the core and replication controllers. These highlights cover changes from
[v0.15.0 to unreleased main](https://github.com/projectcapsule/capsule/compare/v0.15.0...main).

## Events 📅

{{< events-calendar >}}

## Security 🔒

* Advisory [GHSA-pvhj-cqh2-rpq8](https://github.com/projectcapsule/capsule-proxy/security/advisories/GHSA-pvhj-cqh2-rpq8) - **High** - Tenant Owners could grant themselves cross-tenant and cluster-scoped read access through `clusterResources` in a namespaced `ProxySetting`. Affects Capsule Proxy `<= 0.14.1`.
* Advisory [GHSA-j46m-jg7v-mcch](https://github.com/projectcapsule/capsule/security/advisories/GHSA-j46m-jg7v-mcch) - **Moderate** - Tenant StorageClass allow-list restrictions could be bypassed because the effective `PersistentVolumeClaim` storage class was not validated.
* Advisory [GHSA-hmrx-qjw7-8p9q](https://github.com/projectcapsule/capsule/security/advisories/GHSA-hmrx-qjw7-8p9q) - **Moderate** - Ingress hostname rules were skipped for `HTTPRoute` resources submitted as `gateway.networking.k8s.io/v1beta1`.
* Advisory [GHSA-grpm-6xcv-8q2x](https://github.com/projectcapsule/capsule/security/advisories/GHSA-grpm-6xcv-8q2x) - **Moderate** - Tenant owners could permanently override platform-managed replica counts on protected replicated objects through the `scale` subresource, which was not covered by the `TenantResource` admission webhooks.
* **(Enterprise)**: Projectcapsule is now providing their releases on an immutable OCI registry, which allows users to verify the integrity of the images and provides a more secure way to distribute the images. Which is not possible on GHCR due to the fact that GHCR does not support immutability of images.
* [OpenShift] Added documentation showing how to prevent CapsuleUsers from modifying OpenShift-managed namespace labels and annotations, including `openshift.io/run-level`, to help prevent SecurityContextConstraints bypasses. [Read More](/docs/operating/setup/openshift/#example-tenant-and-tenantowners)

## Breaking Changes ⚠️

* **Capsule**: `Tenant.status.classes.priority`, `Tenant.status.classes.runtime`, and `Tenant.status.classes.gateway` are no longer populated. Class policies can now differ between namespaces. Inspect the [effective RuleStatus](/docs/rules/#order-and-scope) and referenced class objects when checking a namespace policy.
* **Capsule**: The binary now requires a `core` or `replications` command. The Helm chart configures both workloads automatically; custom manifests must run both commands to retain replication support. See [PR #2303](https://github.com/projectcapsule/capsule/pull/2303).
* **Proxy**: A namespaced [`ProxySetting`](/docs/proxy/proxysettings/#proxysetting) can no longer grant `clusterResources`. Move existing grants to a [`GlobalProxySettings`](/docs/proxy/proxysettings/#globalproxysettings), which requires the `ProxyClusterScoped` feature gate.

## Features ✨

### All classes in namespace rules

All class families now support defaulting and enforcement through the
[namespace rules API](/docs/rules/). Administrators can give namespaces within
the same Tenant different class profiles, with namespace selectors, audiences,
CEL conditions, and `allow`, `deny`, or `audit` enforcement.

| Class family | Enforcement | Defaulting |
|---|---|---|
| StorageClass, VolumeAttributesClass, VolumeSnapshotClass | [Storage rules](/docs/rules/enforcement/storage/#classes) | [Storage mutations](/docs/rules/mutate/storage/#classes) |
| IngressClass, GatewayClass | [Network rules](/docs/rules/enforcement/network/#classes) | [Ingress mutations](/docs/rules/mutate/ingress/#classes) |
| PriorityClass, RuntimeClass | [Workload rules](/docs/rules/enforcement/workloads/#priority-classes), [runtime classes](/docs/rules/enforcement/workloads/#runtime-classes) | [Workload mutations](/docs/rules/mutate/workloads/#classes) |
| DeviceClass | [Device rules](/docs/rules/enforcement/devices/#classes) | [Device mutations](/docs/rules/mutate/devices/#classes) |

The new system takes precedence over legacy **defaulting** for each class family.
When the effective namespace profile for the requesting audience configures a
StorageClass, PriorityClass, RuntimeClass, IngressClass, or GatewayClass mutation,
Capsule skips the corresponding legacy Tenant default. This also applies when
that mutation's condition is false, so the result does not depend on webhook
order. Namespaces without such an assignment retain legacy defaulting.
[PR #2343](https://github.com/projectcapsule/capsule/pull/2343)

Legacy Tenant class restrictions remain an additional boundary during migration:
the resulting class must pass both the legacy checks and namespace rules.
Mutations run before enforcement. Use `merge` to preserve an existing class, or
`replace` where supported to override it, including a native Kubernetes default.
DeviceClass defaults only fill missing names. See the
[PriorityClass migration guide](/docs/rules/enforcement/workloads/#migration) and
[StorageClass defaulting guide](/docs/rules/mutate/storage/#legacy-tenant-defaults).

### Health checks for replications

`TenantResource` and `GlobalTenantResource` can now wait for applied resources to
become healthy before reporting `Ready=True`. Enable waiting with:

```yaml
spec:
  healthChecks:
    wait: true
    timeout: 5m
```

Capsule uses Flux's kstatus evaluation by default and supports custom CEL
expressions for resources with their own readiness signals. The `Healthy`
condition reports progress, failures, and timeouts. Existing `dependsOn`
references wait for health as well when the dependency enables health checks,
so dependent replications can wait for a rollout to finish.

Health checks are opt-in; without them, readiness continues to mean successful
resource application. The replication's execution identity needs `get` access
to its applied targets. See [health checks](/docs/replications/#health-checks)
and [PR #2303](https://github.com/projectcapsule/capsule/pull/2303).

### Resource-watch triggers for replications

Replications can react to persisted source-resource changes through
`spec.triggers`. Select resource types, operations, and object labels, then use
CEL conditions to reconcile only for relevant changes, such as changes to
ConfigMap data. `spec.triggerMinInterval` coalesces bursts and limits triggered
reconciliation frequency.

TenantResource triggers watch sources in the namespace containing the
TenantResource. GlobalTenantResource triggers can select source namespaces
independently of their replication destinations. Watches use the replication's
execution identity, which needs `list` and `watch` access to the selected sources.
Triggers are best effort; keep `resyncPeriod` for periodic recovery. See
[resource watches](/docs/replications/#resource-watches) and
[PR #2289](https://github.com/projectcapsule/capsule/pull/2289).

### Separate core and replication controllers

Capsule now runs its `core` and `replications` commands in separate workloads.
The core controller handles admission and namespace profiling; the replication
controller handles TenantResources, GlobalTenantResources, source watches, and
health checks. Each has its own leader-election lease, allowing replication
work to be tuned independently of admission.

Helm upgrades add the replication workload automatically, using Deployments by
default. Existing manager and pod settings are inherited; use
`manager.controllers.replications` to override replication replicas, resources,
workers, and API request budgets. See the
[chart values](https://github.com/projectcapsule/capsule/blob/main/charts/capsule/values.yaml)
and [PR #2303](https://github.com/projectcapsule/capsule/pull/2303).

Replication reconciliation also reuses unchanged application results to avoid
unnecessary target writes and speed up repeated resyncs. See
[PR #2311](https://github.com/projectcapsule/capsule/pull/2311).

### More improvements

* **Controller availability**: The Helm chart adds preferred pod anti-affinity and an optional `PodDisruptionBudget` to help keep controllers available during node maintenance. See [high availability](/docs/operating/setup/installation/#high-availability).
* **Namespace cleanup**: `CapsuleConfiguration.spec.namespaceCleanup` adds a configurable grace period and retained finalizers, giving external controllers time to finish cleanup before Capsule removes other finalizers. See [PR #2313](https://github.com/projectcapsule/capsule/pull/2313).
* **ListenerSets**: [Gateway reference mutations](/docs/rules/mutate/ingress/#listenersets) can default or replace ListenerSet parent references in selected namespaces, with Tenant/Namespace templates.
* **OpenShift**: The Helm chart has new OpenShift toggles. See the [OpenShift guide](/docs/operating/setup/openshift/#helm-chart-values) for a complete values example:

   * [`global.openshift.enabled`](/docs/operating/setup/openshift/#openshift-toggle): Configures OpenShift in one go.
   * `global.openshift.requiredScc`: Sets the SCC requested on all pods (default `restricted-v2`). With `restricted-v3`, `hostUsers: false` is set on all pods, including the jobs.
   * [`openshift.etcdEncryption.enabled`](/docs/operating/setup/openshift/#etcd-encryption): Excludes the OpenShift `kube-storage-version-migrator` from the replication webhook, which is required for `TenantResource` and `GlobalTenantResource` replication when etcd encryption is enabled.

## Documentation 📚

We have added new documentation for a better experience. See the following topics:

* **[Best Practices for Tenants](/docs/operating/best-practices/tenants/)**
* **[Best Practices for Networking](/docs/operating/best-practices/networking/)**
* **[Best Practices for Workloads](/docs/operating/best-practices/workloads/)**

## Ecosystem 🌐

Dedicated Addons joining the capsule ecosystem

* [Change Windows](https://change-windows.addons.projectcapsule.dev/): Change Windows helps organizations plan routine IT maintenance with fewer surprises and less manual coordination. It gives teams advance notice and can prevent conflicting changes while planned work is underway. It can also pause development environments overnight and bring them back in the morning, helping control infrastructure costs. These routines run automatically on your Kubernetes platform, so teams can spend less time coordinating maintenance and more time delivering services.

* [Resource Permits](https://resource-permits.addons.projectcapsule.dev/): Resource Permits helps platform teams offer services without handling every request manually or handing out broad administrator access. Teams request a predefined service, reviewers decide whether to approve it, and Kubernetes tracks the resources and their lifecycle. Requests can be made through the Kubernetes API, the kubectl plugin, or Headlamp.

Newly added documentation to integrate Capsule with other applications:

* [Opensearch](/ecosystem/integrations/opensearch/)
* [External Secrets Operator](/ecosystem/integrations/eso/)
* [Headlamp Plugin](/ecosystem/integrations/headlamp/#plugins)

## Roadmap 🗺️

In the upcoming releases we are planning to work on the following features:

  * Capsule: Porting more Properties to the Namespace Rule Approach.
  * Capsule: Adding Generic Implementation for `Global`/`TenantResources`.
  * Website: Improving the documentation with more examples and use-cases.
