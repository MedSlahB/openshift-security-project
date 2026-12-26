# OpenShift DevSecOps Lab

Final-year engineering project: securing and automating application delivery on a local OpenShift cluster (CodeReady Containers). It is an educational lab, not a production or high-availability setup.

## Delivery flow

```mermaid
flowchart LR
  A[app repository] --> B[Tekton: clone]
  B --> C[Buildah: build and push]
  C --> D[Update Git manifest]
  D --> E[Argo CD sync]
  E --> F[OpenShift]
```

Application code and deployment manifests: https://github.com/MedSlahB/app

## Status

`recovered/` holds configuration exported from the lab cluster on 26 December 2026 (OpenShift 4.19.3). `scenarios/` holds study scenarios. Unless noted, files have not been re-tested.

| Area | Evidence |
|---|---|
| Tekton pipeline | The cluster recorded successful runs |
| Argo CD | Application last reported Synced and Healthy |
| RBAC, SCC bindings, network policies | Enforcement tested |
| Keycloak with PostgreSQL | Single Sign-On tested |
| Loki, Promtail, Grafana | Visualization recorded |
| SonarQube, Nexus, Linkerd, ServiceMonitor | Verified |

## Secrets

No passwords belong in this repository. Before applying the Keycloak scenario:

```bash
oc create secret generic keycloak-db-secret -n security-tools --from-literal=password='<choose>'
oc create secret generic keycloak-admin-secret -n security-tools --from-literal=password='<choose>'
```

For `recovered/keycloak`:

```bash
oc create secret generic keycloak-credentials -n keycloak \
  --from-literal=keycloak-admin-password='<choose>' \
  --from-literal=kc-db-password='<db-password>' \
  --from-literal=postgresql-password='<db-password>'
```

Set user passwords for the demo realm in the Keycloak console. `application/vulnerable-app` contains deliberately weak logins for security testing: never expose it.

