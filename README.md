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
| Tekton pipeline | Recovered. The cluster recorded successful runs |
| Argo CD | Recovered. Application last reported Synced and Healthy |
| RBAC, SCC bindings, network policies | Recovered. Enforcement not re-tested |
| Keycloak with PostgreSQL | Recovered deployment. Single Sign-On not demonstrated |
| Loki, Promtail, Grafana | Recovered configuration |
| SonarQube, Nexus, Linkerd, ServiceMonitor | Scenario manifests only, not verified |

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

## Known limitations

- The build task runs privileged and skips TLS verification.
- The recovered pipeline reuses one image tag.
- The GitHub trigger does not verify a webhook secret.
- Grafana allows anonymous users with the Admin role.
- The DNS network policy allows only port 53; OpenShift DNS pods typically need 5353.
- Some scenarios use `ClusterTask`, removed from recent OpenShift Pipelines releases.
- The recovered files do not include the pipeline service account, storage claim or Helm chart (the chart is in the app repository).
