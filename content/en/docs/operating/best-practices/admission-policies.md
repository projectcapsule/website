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
