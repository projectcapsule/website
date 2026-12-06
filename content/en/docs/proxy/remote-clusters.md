---
title: Remote cluster routing
description: >
  Route selected cluster-scoped requests to another Kubernetes cluster.
weight: 4
---

An administrator can use `GlobalProxySettings.spec.cluster` to send matching requests to another Kubernetes cluster. Clients keep connecting to Capsule Proxy with their source-cluster credentials. The proxy authenticates them locally, selects a destination from the matching rules, and impersonates the resolved caller on that destination.

Unlike [local selector grants](/docs/proxy/proxysettings/#globalproxysettings), a remote rule does not grant Kubernetes permissions. The destination's native RBAC must authorize every operation, including `List` and `Get`.

## Prerequisites

- Install a Capsule Proxy build and CRDs that include `GlobalProxySettings.spec.cluster`. Upgrade the CRDs and every proxy replica together.
- Enable the `ProxyClusterScoped` feature gate:

  ```yaml
  options:
    extraArgs:
    - --feature-gates=ProxyClusterScoped=true
  ```

- Make the destination API server reachable from the proxy Pods. The referenced resources must be cluster-scoped and returned by discovery on the destination; they do not need to exist in the source cluster.
- Grant the proxy's destination credentials permission to create `SubjectAccessReview` objects and impersonate the required users, groups, and ServiceAccounts. The destination must separately grant the resulting callers access to their resources.
- Keep `GlobalProxySettings` and the referenced credentials under administrator control.

By default, callers must be recognized as Capsule identities in the source cluster. Set `--require-capsule-user=false` to admit other authenticated subjects with matching rules. Ignored identities and explicitly allowed resource paths retain their local forwarding behavior.

See the [GlobalProxySettings API reference](/docs/proxy/reference/#globalproxysettingsspeccluster) for the field definitions.

## Store the destination kubeconfig

Create a Secret in the **source cluster**, where Capsule Proxy runs. In these examples, `source-admin` is an administrator context for that cluster and `destination-admin` is an administrator context for the destination.

The current context in the kubeconfig must select an HTTPS API server and inline token or client certificate credentials. Embed the certificate authority and certificate/key data when using them. File references, executable credential plugins, `auth-provider` plugins, and embedded impersonation settings are unsupported. A kubeconfig that relies on a workstation's login plugin cannot be used unchanged.

```shell
kubectl --context=source-admin -n capsule-system create secret generic operator-cluster \
  --from-file=kubeconfig=./destination.kubeconfig
```

The namespace must already exist. The proxy must be able to read the Secret. The kubeconfig identity establishes the connection; forwarded resource operations run as the resolved caller.

## Route a user's database requests

Assume the destination serves a cluster-scoped `Database` resource in API group `custom-api.customer`. Save this manifest as `solar-proxy-settings.yaml`:

```yaml
apiVersion: capsule.clastix.io/v1beta1
kind: GlobalProxySettings
metadata:
  name: solar-proxy-settings
spec:
  cluster:
    kubeconfig:
      secretName: operator-cluster
      secretNamespace: capsule-system
      secretKey: kubeconfig
  rules:
  - subjects:
    - kind: User
      name: alice
    clusterResources:
    - apiGroups:
      - custom-api.customer
      resources:
      - databases
      operations:
      - Get
      - List
      - Create
      - Update
      - Patch
      - Delete
```

Apply the setting to the source cluster:

```shell
kubectl --context=source-admin apply -f solar-proxy-settings.yaml
```

`secretKey` is optional and defaults to `kubeconfig`. Use plural resource names from destination discovery, such as `databases`, rather than the Kind `Database`. API groups can optionally include a version, such as `custom-api.customer/v1`. Use an empty string for the core API group.

Alice also needs native RBAC on the **destination**. For example, save the following as `destination-database-rbac.yaml` and apply it with the destination administrator context:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: solar-database-client
rules:
- apiGroups:
  - custom-api.customer
  resources:
  - databases
  verbs:
  - get
  - list
  - create
  - update
  - patch
  - delete
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: solar-database-alice
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: solar-database-client
subjects:
- apiGroup: rbac.authorization.k8s.io
  kind: User
  name: alice
```

```shell
kubectl --context=destination-admin apply -f destination-database-rbac.yaml
```

This RBAC authorizes Alice's resource operations. It is separate from the impersonation and review permissions needed by the kubeconfig identity.

After the setting becomes ready, Alice can use a kubeconfig context pointing at Capsule Proxy, shown here as `proxy-alice`:

```shell
kubectl --context=proxy-alice get databases.custom-api.customer
kubectl --context=proxy-alice get databases.custom-api.customer solar-db
```

These requests read the destination's objects. Create, update, patch, and delete requests covered by the rule also use the destination; they do not persist objects in the source cluster. A matching remote rule cannot bypass destination `resourceNames` restrictions or other native RBAC denials.

## Groups, ServiceAccounts, and read-only routes

Subjects in a rule are alternatives. This setting routes read requests from either the `database-observers` group or the source ServiceAccount `automation/database-reader` to the same destination:

```yaml
apiVersion: capsule.clastix.io/v1beta1
kind: GlobalProxySettings
metadata:
  name: database-observers
spec:
  cluster:
    kubeconfig:
      secretName: operator-cluster
      secretNamespace: capsule-system
  rules:
  - subjects:
    - kind: Group
      name: database-observers
    - kind: ServiceAccount
      name: system:serviceaccount:automation:database-reader
    clusterResources:
    - apiGroups:
      - custom-api.customer
      resources:
      - databases
```

Omitting `operations` enables `List` and `Get`. The destination must authorize each resulting identity independently. A ServiceAccount subject uses its full username, including the source namespace; it does not select the same account name in other namespaces.

To route watches too, set:

```yaml
operations: [Get, List, Watch]
```

## Operations and routing decisions

| Operation | Kubernetes verb | Typical request |
| --- | --- | --- |
| `List` | `list` | Read a collection |
| `Get` | `get` | Read one named object |
| `Watch` | `watch` | Watch a collection or named selection |
| `Create` | `create` | Create an object with POST |
| `Update` | `update` | Replace an object with PUT |
| `Patch` | `patch` | Patch an object with PATCH |
| `Delete` | `delete` | Delete one named object |
| `DeleteCollection` | `deletecollection` | Delete a collection |

Omitted operations default to `List` and `Get`. Legacy `[List]` also includes `Get`; it does not include `Watch`. `Update` does not include `Patch`, and `Delete` does not include `DeleteCollection`. Operations other than `List` and `Get` require `spec.cluster`.

Only matching subjects, API groups, resources, and operations route remotely. Other requests stay local. For example, with `operations: [Create, Update, Delete]`, a database GET still goes to the source cluster. Include every operation that should use the destination.

This version supports cluster-scoped resources only. Requests for namespaced resources stay local, and remote label selectors are unsupported. Omit `selector` from remote rules; a nonempty selector makes the setting unready. Use destination RBAC for access restrictions. Client query selectors, pagination, resource versions, response bodies, errors, and watch streams retain their upstream behavior.

Settings that select the same Secret namespace/name/key share a destination connection. Matching settings that select different Secret references return `Conflict` (409), even when the kubeconfigs use the same server URL. A matching remote route overlapping a local selector grant also returns 409.

A matching unready or invalid destination returns `ServiceUnavailable` (503), without falling back to the source cluster. Upstream transport errors return `BadGateway` (502). The destination's own responses, including RBAC denials, pass through unchanged.

## Readiness and credential changes

Inspect the setting in the source cluster:

```shell
kubectl --context=source-admin get globalproxysettings solar-proxy-settings
kubectl --context=source-admin get globalproxysettings solar-proxy-settings -o yaml
kubectl --context=source-admin wait globalproxysettings/solar-proxy-settings \
  --for=condition=Ready --timeout=60s
```

`status.observedGeneration` and the `Ready` condition's `observedGeneration` identify the processed specification. For example, a missing Secret produces this status excerpt:

```yaml
status:
  observedGeneration: 1
  conditions:
  - type: Ready
    status: "False"
    reason: SecretUnavailable
    message: cannot read the referenced kubeconfig Secret
    observedGeneration: 1
```

| Reason | Meaning |
| --- | --- |
| `SecretUnavailable` | The referenced Secret cannot be read |
| `SecretKeyMissing` | The selected key is missing or empty |
| `InvalidKubeconfig` | The kubeconfig is invalid or uses unsupported credentials |
| `ConnectionFailed` | Destination connectivity or discovery failed |
| `InvalidRules` | A rule is unsupported or does not match destination discovery |
| `Reconciling` | Settings or credentials changed while a connection was being prepared |

Readiness reports configuration, connectivity, and discovery. It does not guarantee that every caller has destination RBAC.

The proxy caches parsed credentials, clients, transports, and discovery. Secret changes invalidate cached credentials; setting updates and deletion invalidate the affected routes. Connectivity and discovery probes run during reconciliation, at most once per shared connection every 30 seconds. Configuration changes affect new requests. Existing watches keep their native Kubernetes lifetime and can still be canceled by their clients.

## Condition metrics

Each proxy replica exposes the following gauge on its [metrics endpoint](/docs/proxy/setup/installation/#metrics):

```promql
capsule_proxy_globalproxysettings_condition{name="solar-proxy-settings",condition="Ready",status="True"}
capsule_proxy_globalproxysettings_condition{name="solar-proxy-settings",condition="Ready",status="False"}
capsule_proxy_globalproxysettings_condition{name="solar-proxy-settings",condition="Ready",status="Unknown"}
```

Exactly one status series is 1 and the others are 0 for each observed setting. `Unknown` represents a missing or outdated condition. Series are removed when a setting is deleted. To select settings reporting a failed condition:

```promql
capsule_proxy_globalproxysettings_condition{condition="Ready",status="False"} == 1
```

## Discovery, reviews, and request cost

Discovery includes remote cluster-scoped resources selected by the caller's matching rules, including APIs absent from the source cluster. Matching `SelfSubjectAccessReview` requests run on the destination and return its native answer. Remote rules do not add local permissions; broad `SelfSubjectRulesReview` responses and OpenAPI definitions remain local.

Clients validating a remote-only CRD against local OpenAPI may need client-side schema validation disabled, for example with `kubectl apply --validate=false`. The destination still performs its native API validation.

Destination API clients use the existing `--client-connection-qps` and `--client-connection-burst` options. When a client explicitly requests impersonation, the proxy reviews each requested group and user on the destination. Many groups can consume the review budget and increase latency. Requests using an authenticated identity without impersonation headers do not require those additional impersonation reviews.
