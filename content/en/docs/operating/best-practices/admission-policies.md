---
title: Admission Policies
weight: 10
description: Recommended Admission Policies to enforce best practices in multi-tenant environments.
---

As Capsule we try to provide a secure multi-tenant environment out of the box, there are however some additional Admission Policies you should consider to enforce best practices in your cluster. Since Capsule only covers the core multi-tenancy features, such as Namespaces, Resource Quotas, Network Policies, and Container Registries, Classes, you should consider using an additional Admission Controller to enforce best practices on workloads and other resources.

## CNPG Cluster

When a Pod controller which can run multiple replicas is subject to an active PodDisruptionBudget, if the replicas field has a value equal to the minAvailable value of the PodDisruptionBudget it may prevent voluntary disruptions including Node drains which may impact routine maintenance tasks and disrupt operations. This policy checks incoming CNPG Clusters and their `.spec.enablePDB` setting.

{{% tabpane lang="yaml" %}}
  {{% tab header="**Engines**:" disabled=true /%}}
  {{< tab header="Kyverno" >}}
---
apiVersion: policies.kyverno.io/v1
kind: ValidatingPolicy
metadata:
  name: pdb-cnpg-cluster-validation
spec:
  validationActions: [Deny]
  evaluation:
    background:
      enabled: false
  matchConstraints:
    namespaceSelector:
      matchExpressions:
        - key: capsule.clastix.io/tenant
          operator: Exists
    resourceRules:
      - apiGroups: ["postgresql.cnpg.io"]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["clusters"]
  validations:
    - expression: >-
        object.spec.?enablePDB.orValue(false) == false || object.spec.?instances.orValue(1) >= 2
      message: "Set `.spec.enablePDB` to `false` for CNPG Clusters when the number of instances is lower than 2."{{< /tab >}}
  {{< tab header="VAP" >}}
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: pdb-cnpg-cluster-validation
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
    - apiGroups: ["postgresql.cnpg.io"]
      apiVersions: ["v1"]
      operations: ["CREATE", "UPDATE"]
      resources: ["clusters"]
    namespaceSelector:
      matchExpressions:
      - key: capsule.clastix.io/tenant
        operator: Exists
  validations:
  - expression: |
      !has(object.spec.enablePDB) ||
      object.spec.enablePDB == false ||
      (has(object.spec.instances) && object.spec.instances >= 2)
    message: "Set `.spec.enablePDB` to `false` for CNPG Clusters when the number of instances is lower than 2."
    messageExpression: |
      'Set `.spec.enablePDB` to `false` for CNPG Clusters when the number of instances is lower than 2. Current instances: ' +
      string(has(object.spec.instances) ? object.spec.instances : 1)
    reason: Invalid
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: pdb-cnpg-cluster-validation-binding
spec:
  policyName: pdb-cnpg-cluster-validation
  validationActions: ["Deny"]{{< /tab >}}
{{% /tabpane %}}

### Enforce EmptDir Requests/Limits

By Defaults `emptyDir` Volumes do not have any limits. This could lead to a situation, where a tenant fills up the node disk. To avoid this, you can enforce limits on `emptyDir` volumes. You may also consider restricting the usage of `emptyDir` with the `medium: Memory` option, as this could lead to memory exhaustion on the node.

{{% tabpane lang="yaml" %}}
  {{% tab header="**Engines**:" disabled=true /%}}
  {{< tab header="Kyverno" >}}
---
# Source: https://kyverno.io/policies/other-mpol/add-emptydir-sizelimit/add-emptydir-sizelimit/
# Scoped to Tenant Namespaces, sets 250Mi, and only patches emptyDir volumes
# (other volumes, such as the projected service account token, contain atomic lists and cannot be patched).
# Controllers are not mutated (autogen is disabled), their Pods are.
# CREATE only: Pod specs are immutable, so mutating on UPDATE blocks updates of existing Pods, such as finalizer removal.
apiVersion: policies.kyverno.io/v1
kind: MutatingPolicy
metadata:
  name: add-emptydir-sizelimit
spec:
  autogen:
    podControllers:
      controllers: []
  matchConstraints:
    namespaceSelector:
      matchExpressions:
        - key: capsule.clastix.io/tenant
          operator: Exists
    resourceRules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE"]
        resources: ["pods"]
  mutations:
    - patchType: ApplyConfiguration
      applyConfiguration:
        expression: >-
          Object{
            spec: Object.spec{
              volumes: object.spec.?volumes.orValue([]).filter(v, has(v.emptyDir)).map(v,
                Object.spec.volumes{
                  name: v.name,
                  emptyDir: Object.spec.volumes.emptyDir{
                    sizeLimit: has(v.emptyDir.sizeLimit) ? v.emptyDir.sizeLimit : "250Mi"
                  }
                }
              )
            }
          }{{< /tab >}}
{{% /tabpane %}}

### Block Ephemeral Containers

Ephemeral containers, enabled by default in Kubernetes 1.23, allow users to use the `kubectl debug` functionality and attach a temporary container to an existing Pod. This may potentially be used to gain access to unauthorized information executing inside one or more containers in that Pod. This policy blocks the use of ephemeral containers.

{{% tabpane lang="yaml" %}}
  {{% tab header="**Engines**:" disabled=true /%}}
    {{< tab header="VAP" >}}
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: block-ephemeral-containers
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      # 1) Regular Pods (ensure spec doesn't carry ephemeralContainers)
      - apiGroups: [""]
        apiVersions: ["v1"]
        resources: ["pods"]
        operations: ["CREATE","UPDATE"]
        scope: "Namespaced"
      # 2) Subresource used by `kubectl debug` to inject ephemeral containers
      - apiGroups: [""]
        apiVersions: ["v1"]
        resources: ["pods/ephemeralcontainers"]
        operations: ["UPDATE","CREATE"]  # UPDATE is typical, CREATE included for future-proofing
        scope: "Namespaced"
  validations:
    # Deny any request that targets the pods/ephemeralcontainers subresource
    - expression: request.subResource != "ephemeralcontainers"
      message: "Ephemeral (debug) containers are not permitted (subresource)."
    # For direct Pod create/update, allow only if the field is absent or empty
    - expression: >
        !has(object.spec.ephemeralContainers) ||
        size(object.spec.ephemeralContainers) == 0
      message: "Ephemeral (debug) containers are not permitted in Pod specs."
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: block-ephemeral-containers-binding
spec:
  policyName: block-ephemeral-containers
  validationActions: ["Deny"]
  matchResources:
    namespaceSelector:
      matchExpressions:
        - key: capsule.clastix.io/tenant
          operator: Exists{{< /tab >}}
  {{< tab header="Kyverno" >}}
---
# Source: https://kyverno.io/policies/other-vpol/block-ephemeral-containers/block-ephemeral-containers/
# Scoped to Tenant Namespaces and enforced. Container names can be allowed with a PolicyException.
apiVersion: policies.kyverno.io/v1
kind: ValidatingPolicy
metadata:
  name: block-ephemeral-containers
spec:
  validationActions: [Deny]
  evaluation:
    background:
      enabled: false
  matchConstraints:
    namespaceSelector:
      matchExpressions:
        - key: capsule.clastix.io/tenant
          operator: Exists
    resourceRules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["pods", "pods/ephemeralcontainers"]
  validations:
    - expression: >-
        object.spec.?ephemeralContainers.orValue([]).all(container,
          has(exceptions.allowedValues) && string(container.name) in exceptions.allowedValues)
      message: "Ephemeral (debug) containers are not permitted."{{< /tab >}}
{{% /tabpane %}}

## Certificates

### Deny ClusterIssuer in Certificates

Often when working in multi-tenant environments, you want to ensure that tenants are not using `ClusterIssuers` to issue certificates, but rather use namespaced `Issuers` within their own namespace. This policy enforces that `cert-manager.io/v1/Certificate` resources do not reference `ClusterIssuers` and that the `Issuer` referenced is in the same namespace as the `Certificate`.

{{% tabpane lang="yaml" %}}
  {{% tab header="**Engines**:" disabled=true /%}}
  {{< tab header="Kyverno" >}}
---
apiVersion: policies.kyverno.io/v1
kind: ValidatingPolicy
metadata:
  name: certificates-only-local-issuer
spec:
  validationActions: [Deny]
  evaluation:
    background:
      enabled: true
  matchConstraints:
    namespaceSelector:
      matchExpressions:
        - key: capsule.clastix.io/tenant
          operator: Exists
    resourceRules:
      - apiGroups: ["cert-manager.io"]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["certificates"]
  validations:
    - expression: object.spec.issuerRef.?kind.orValue('Issuer') != 'ClusterIssuer'
      message: "Certificates must not reference ClusterIssuers; use a namespaced Issuer in the same namespace."
    - expression: object.spec.issuerRef.?namespace.orValue(object.metadata.namespace) == object.metadata.namespace
      message: "Certificates must reference an Issuer in the same namespace (spec.issuerRef.namespace must be empty or equal to the Certificate namespace)."{{< /tab >}}
{{% /tabpane %}}

### Deny ClusterIssuer in Gateways

Deny to usage of ClusterIssuers in Gateways by checking for the `cert-manager.io/cluster-issuer` annotation. This ensures that tenants use namespaced issuer mechanisms instead.

The policy is evaluated at admission. To also scan existing Gateways, enable `evaluation.background` and allow the Kyverno reports controller to read Gateways:

```yaml
reportsController:
  rbac:
    clusterRole:
      extraResources:
        - apiGroups: ["gateway.networking.k8s.io"]
          resources: ["gateways"]
          verbs: ["get", "list", "watch"]
```

{{% tabpane lang="yaml" %}}
  {{% tab header="**Engines**:" disabled=true /%}}
  {{< tab header="Kyverno" >}}
---
apiVersion: policies.kyverno.io/v1
kind: ValidatingPolicy
metadata:
  name: gateways-deny-cluster-issuer-annotation
spec:
  validationActions: [Deny]
  evaluation:
    background:
      enabled: false
  matchConstraints:
    namespaceSelector:
      matchExpressions:
        - key: capsule.clastix.io/tenant
          operator: Exists
    resourceRules:
      - apiGroups: ["gateway.networking.k8s.io"]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["gateways"]
  validations:
    - expression: object.metadata.?annotations[?'cert-manager.io/cluster-issuer'].orValue('') == ''
      message: "Gateways must not use cert-manager.io/cluster-issuer; use namespaced issuer mechanisms instead."{{< /tab >}}
{{% /tabpane %}}

### Selective ClusterIssuers

Allow certain ClusterIssuers within Tenants. The policy reads the ClusterIssuer, so Kyverno needs read access to ClusterIssuers:

```yaml
admissionController:
  rbac:
    clusterRole:
      extraResources:
        - apiGroups: ["cert-manager.io"]
          resources: ["clusterissuers"]
          verbs: ["get", "list", "watch"]
```

{{% tabpane lang="yaml" %}}
  {{% tab header="**Engines**:" disabled=true /%}}
  {{< tab header="Kyverno" >}}
---
apiVersion: policies.kyverno.io/v1
kind: ValidatingPolicy
metadata:
  name: certificates-restrict-clusterissuer-by-tenant-label
spec:
  validationActions: [Deny]
  evaluation:
    background:
      enabled: false
  matchConstraints:
    namespaceSelector:
      matchExpressions:
        - key: capsule.clastix.io/tenant
          operator: Exists
    resourceRules:
      - apiGroups: ["cert-manager.io"]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["certificates"]
  matchConditions:
    - name: uses-clusterissuer
      expression: object.spec.issuerRef.?kind.orValue('Issuer') == 'ClusterIssuer'
  variables:
    - name: certManagedBy
      expression: object.metadata.?labels[?'capsule.clastix.io/managed-by'].orValue('')
    - name: clusterIssuerManagedBy
      expression: >-
        dyn(resource.Get("cert-manager.io/v1", "clusterissuers", "", object.spec.issuerRef.name))
          .?metadata.labels[?'company.com/tenant'].orValue('')
  validations:
    - expression: >-
        variables.certManagedBy != '' && variables.clusterIssuerManagedBy != '' &&
        variables.certManagedBy == variables.clusterIssuerManagedBy
      messageExpression: >-
        'ClusterIssuer is only allowed when the Certificate label capsule.clastix.io/managed-by (' + variables.certManagedBy +
        ') matches the referenced ClusterIssuer label company.com/tenant (' + variables.clusterIssuerManagedBy + ').'{{< /tab >}}
{{% /tabpane %}}
