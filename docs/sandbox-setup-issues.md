# Sandbox setup: known issues and fixes

Problems hit while bringing up a personal hello-azure sandbox from a fork of this repository, with the
symptom you see, the cause, and the fix. They are grouped in the order you meet them during setup.

Placeholders: `<env>` is the `env` value in `02_infrastructure/environments/test/00-parameters-day-2.auto.tfvars`,
`<rg>` the core resource group, `<domain>` the sandbox domain (e.g. `sb-<name>.unique.dev`). Most commands assume
the namespace `unique`.

## Permissions you need

Check these before you start. Missing ones show up later as `403`, `401` or `Forbidden` errors that look like
bugs.

### Azure and Entra ID (to run Terraform)

The full breakdown, per Terraform stage and identity, is in [01_bootstrap/README.md → Required permissions](../01_bootstrap/README.md#required-permissions).
For a sandbox where you run every stage as your own user:

| Scope | Role | Needed for |
|---|---|---|
| Subscription | `Owner` | Creating all resources, ~35 role assignments, 6 custom roles and a management lock; registering resource providers. `Contributor` is not enough. |
| Entra ID | `Groups Administrator` + `Cloud Application Administrator` (or `Global Administrator`) | `day-0`: the `Terraform` app registration and its federated credentials. `day-2`: security groups, the Argo CD app registration and its role assignments. |
| Entra ID | `Privileged Role Administrator` (or `Global Administrator`) | Only for `day-0` when you use the `Terraform` identity: granting it Microsoft Graph application permissions |
| Entra ID, Argo CD enterprise app | `Cloud Application Administrator` | Only for Argo CD OIDC login: admin consent for `openid`, `profile`, `email`, `User.Read`, which `day-2` doesn't grant |
| Azure OpenAI | Quota in the region (`swedencentral`) | Every model in `openai_cognitive_accounts` at its `sku_name` and `sku_capacity`; otherwise `day-2` fails on that deployment |

Unique names: Key Vault, storage, ACR, Redis and Cognitive Services names must be unique across all of Azure, and
custom role names across the tenant. Pick an `env` nobody else uses.

### Your user, after Terraform

Granted by `day-2` when your Entra object ID (`az ad signed-in-user show --query id -o tsv`) is in the tfvars:

| tfvars list | Role you get | Needed for |
|---|---|---|
| `cluster_admin_user_ids` | `Azure Kubernetes Service RBAC Cluster Admin`, `Azure Kubernetes Service Cluster User Role` | `az aks get-credentials` and every `kubectl` command ([1.3](#13-forbidden-for-your-own-user)) |
| `keyvault_secret_writer_user_ids` | `Key Vault Secrets Officer` on the core vault `hakv1<env>`, through a group | Storing and reading the Zitadel PAT `manual-zitadel-scope-mgmt-pat` ([5.2](#52-scope-management-pat)) |
| `telemetry_observer_user_ids` | Telemetry Observer (custom role) | Optional: reading monitoring data |
| `aks_api_server_authorized_ip_ranges` | (network, not a role) | Reaching a public API server from your current IP ([1.1](#11-kubectl-times-out)) |

The group-based Key Vault role only exists when `entra_groups_enabled` is on. Azure role assignments can take a
few minutes to apply.

Mirroring with `az acr import` needs `Microsoft.ContainerRegistry/registries/importImage/action` on
`uqhacr<env>` (`Contributor` or `Owner`); `AcrPush` alone isn't enough. Subscription `Owner` covers it.

### Outside Azure

| System | What you need | Needed for |
|---|---|---|
| GitHub | Your own fork of `hello-azure-v2`, with push access to `main` | Argo CD deploys from your fork's `main`. A fork of a public repository is **always public**: never commit secrets, tokens or passwords. Argo CD reads it without credentials. |
| `uniquecr.azurecr.io` | A pull token (username and password) | Mirroring Unique's images and Helm charts (`mirroring/test/app.unique.yaml`, [3.2](#32-mirroring-unique-images-fails-with-401)) |
| `Unique-AG/infrastructure` | Permission to open a pull request, and a review from the team that owns the `unique.dev` zone | Delegating your sandbox subdomain, without which no certificate is issued ([4.1](#41-certificates-are-not-issued)) |
| Zitadel | The root user from `zitadel/zitadel.yaml` (`FirstInstance.Org.Human`) for the first login | Creating the scope-management service user, giving it the **instance** role `IAM_OWNER`, and creating the project and app ([5.2](#52-scope-management-pat)) |
| Argo CD | `admin` password from `argocd-initial-admin-secret` (needs cluster access) | Syncing apps in the UI ([2.5](#25-argo-cd-login)) |

## Quick lookup

| Symptom | Section |
|---|---|
| `kubectl` times out | [1.1](#11-kubectl-times-out) |
| `InvalidPrivateDNSZoneMode` on `terraform apply` | [1.2](#12-invalidprivatednszonemode) |
| `Forbidden: User "…" cannot list resource "pods"` | [1.3](#13-forbidden-for-your-own-user) |
| External Secrets `Identity not found`, charts fail with `401 unauthorized` | [1.4](#14-hard-coded-identities-break-after-the-cluster-is-recreated) |
| Resources still named `…test` (`hakv2test`, `uqhacrtest`) | [1.5](#15-upstream-names-and-ids-left-in-the-values) |
| `no matches for kind "ApplicationSet"` / `"ExternalSecret"` during bootstrap | [2.2](#22-crds-missing-on-an-empty-cluster) |
| Helm `conflict with "argocd-controller"` | [2.3](#23-helm-4-server-side-apply-conflicts) |
| Apps deploy upstream values / `uqhacrtest` images | [2.4](#24-apps-deploy-from-the-upstream-repository) |
| Can't log in to Argo CD | [2.5](#25-argo-cd-login) |
| Your `kubectl` change is reverted | [2.6](#26-manual-changes-are-reverted) |
| Pushed, but nothing changes / app `OutOfSync` | [2.7](#27-pushed-changes-are-not-deployed) |
| `You can't use routes without gateway.networking.k8s.io CRDs installed` | [2.8](#28-gateway-api-crd-error-on-first-sync) |
| `ImagePullBackOff` | [3.1](#31-imagepullbackoff) |
| Mirroring `app.unique.yaml` fails with `401` | [3.2](#32-mirroring-unique-images-fails-with-401) |
| Certificates `READY=False`, `kong-gateway` `FailedMount … proxy-cert` | [4.1](#41-certificates-are-not-issued) |
| `zitadel-init` keeps failing | [5.1](#51-zitadel-init-fails) |
| scope-management can't reach Zitadel / chat migration fails | [5.2](#52-scope-management-pat) |
| Login works but roles or menus are wrong | [5.3](#53-zitadel-ids-in-the-values-files) |
| `ECONNREFUSED …:5672` | [6.1](#61-rabbitmq-connection-refused) |
| `sbx-storage` pod `Pending`, PVC unbound | [6.2](#62-sbx-storage-pvc-stays-pending) |
| Admin Settings lacks Feature Flags / Theme Editor | [7.1](#71-admin-settings-menu-is-missing-entries) |

---

## 1. Cluster access and Terraform

### 1.1 `kubectl` times out

**Cause:** the AKS API server is private (`aks_private_cluster_enabled = true`, the default). It is only reachable
from inside the VNet; `az aks command invoke` is the only way in from a laptop.

**Fix:** make the API server public with an IP allowlist in the day-2 tfvars, then `terraform apply` in `day-2`:

```hcl
aks_private_cluster_enabled         = false
aks_api_server_authorized_ip_ranges = ["<your-public-ip>/32"]
```

Get your IP with `curl -s ifconfig.me`. When it changes (other network, VPN), update the list and apply again.

> Switching between private and public **recreates the cluster**. Expect [1.4](#14-hard-coded-identities-break-after-the-cluster-is-recreated)
> afterwards.

### 1.2 `InvalidPrivateDNSZoneMode`

**Cause:** private-only settings (`private_dns_zone_id`, `private_cluster_public_fqdn_enabled`) were passed to a
public cluster. **Fix:** already handled in `02_infrastructure/day-2/22-kubernetes.tf`; they are `null`/`false` when
the cluster is public. Pull the latest version if you see it.

### 1.3 `Forbidden` for your own user

**Cause:** the cluster uses Azure RBAC for Kubernetes. Being Owner on the subscription is not enough; you need
**Azure Kubernetes Service RBAC Cluster Admin** (and **Cluster User Role** to get a kubeconfig).

**Fix:** add your Entra object ID (`az ad signed-in-user show --query id -o tsv`) to `cluster_admin_user_ids` in the
day-2 tfvars and apply. `25-role-assignments.tf` grants both roles. The identity that runs Terraform is skipped,
because Azure already grants it and a second assignment fails with `409`.

### 1.4 Hard-coded identities break after the cluster is recreated

**Symptoms:** ExternalSecrets show `Identity not found`; Argo CD can't pull charts from `uqhacr<env>.azurecr.io`
(`401 unauthorized`); every app depending on Key Vault secrets fails.

**Cause:** values files contain the client IDs of identities that are created *with* the cluster. Recreating the
cluster deletes them and creates new ones with new IDs.

**Fix:** look up the new IDs and replace them in `03_applications/test/values`:

```bash
# Key Vault CSI identity (secret-store.yaml, backend-services/_all.yaml, chat-task-scheduler.yaml, assistants-core.yaml, argo-azure-entra-secret.yaml)
az aks show -g <rg> -n aks-<env> --query addonProfiles.azureKeyvaultSecretsProvider.identity.clientId -o tsv
# Kubelet identity (cert-manager/cluster-issuer.yaml)
az aks show -g <rg> -n aks-<env> --query identityProfile.kubeletidentity.clientId -o tsv
# Workload identity
az identity show -g <rg> -n aks-id-<env> --query clientId -o tsv
```

Then push, sync `external-secrets` first, and make External Secrets retry:

```bash
for es in $(kubectl -n unique get externalsecret -o name); do
  kubectl -n unique annotate $es force-sync=$(date +%s) --overwrite
done
kubectl -n unique get externalsecret   # expect READY=True
```

Pulling container images needs no secret: the kubelet identity has `AcrPull` through Terraform.

### 1.5 Upstream names and IDs left in the values

**Cause:** the values in `03_applications/test` come from upstream and reference the upstream environment
(`hakv2test`, `uqhacrtest`, `uqharedis-test-*`, another tenant ID).

**Fix:** run `scripts/set-env.sh` (see `scripts/Readme.md`). It reads `env` from the day-2 tfvars and rewrites
Key Vault, registry, identity, storage and Redis names; `--check` lists what still differs. It does **not** change
client IDs or the tenant ID: set those by hand ([1.4](#14-hard-coded-identities-break-after-the-cluster-is-recreated);
tenant from `az account show --query tenantId -o tsv`).

---

## 2. Bootstrap and Argo CD

### 2.1 `helmfile` not found

Install it with the other prerequisites (see the root README): `brew install helm helmfile && helmfile init`.

### 2.2 CRDs missing on an empty cluster

**Symptom:** `helmfile apply` fails with `no matches for kind "ApplicationSet"` or `"ExternalSecret"`.

**Cause:** on a new cluster the CRDs don't exist yet, and Helm validates manifests before installing.

**Fix:** already handled in `03_applications/argo-bootstrap.yaml.gotmpl`: a presync hook applies the External
Secrets CRDs in the version from `apps/system/external-secrets.yaml`, and both releases use
`disableValidationOnInstall`. Pull the latest version and rerun
`helmfile apply -e test -f argo-bootstrap.yaml.gotmpl`.

### 2.3 Helm 4 server-side apply conflicts

**Symptom:** `conflict with "argocd-controller"` when re-applying the bootstrap.

**Cause:** Argo CD manages itself, so it owns fields Helm also sets. Helm 4 uses server-side apply and refuses.

**Fix:** `helmfile apply -e test -f argo-bootstrap.yaml.gotmpl --args="--force-conflicts"`. If a pre-upgrade hook
times out after a dropped connection, rerun with `--args="--force-conflicts --timeout 10m"`.

### 2.4 Apps deploy from the upstream repository

**Symptom:** after a sync, settings or images from upstream come back (`uqhacrtest…`, the upstream Argo CD domain).

**Cause:** the ApplicationSets were applied with the upstream repository URL (`Unique-AG/hello-azure-v2`), so the
apps render values from there instead of your fork.

**Check and fix:**

```bash
kubectl -n unique get applications -o custom-columns='NAME:.metadata.name,REPO:.spec.sources[0].repoURL'
helmfile apply -e test -f argo-bootstrap.yaml.gotmpl -l name=argo-appsets   # re-applies them from your fork
```

### 2.5 Argo CD login

- **Admin password:** `kubectl -n unique get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d`
- **Entra ID (OIDC) login fails or admin is disabled:** the login mode is set by `argoAuth` (bootstrap) and by the
  `argo-auth-<mode>.yaml` values file. See "Argo CD login mode" in `03_applications/README.md`, including how to get
  back in when OIDC breaks.

### 2.6 Manual changes are reverted

**Cause:** apps with self-heal put the live state back to Git. Argo CD always renders from your fork's `main` on
GitHub, never from your local checkout. **Fix:** change the values file and push. Use `kubectl` only for things
outside Git (restarts, deleting stuck resources).

### 2.7 Pushed changes are not deployed

**Symptom:** the push is on `main`, but the cluster still runs the old values; the app shows `OutOfSync`.

**Cause:** most apps have `autoSync: false`. A push only marks them `OutOfSync`.

**Fix:** sync the app in the UI after every push, then check:

```bash
kubectl -n unique get applications -o custom-columns=NAME:.metadata.name,SYNC:.status.sync.status | grep OutOfSync
```

Two traps:

- **Sync reports success but nothing changed.** Seen on apps with a database-migration hook: the first sync ran
  only the hook. Sync again and check that the app is `Synced`.
- **Stuck on "waiting for completion of hook".** Terminate the operation (UI: Sync status → Terminate), then sync
  again.

### 2.8 Gateway API CRD error on first sync

**Symptom:** `You can't use routes without gateway.networking.k8s.io CRDs installed` on `backend-service-*` or
`web-app-*` apps.

**Cause:** the apps rendered before `aks-extensions` created the Gateway API CRDs.

**Fix:** refresh and sync the app again. On a new cluster, don't use "Sync all"; sync in wave order:
system apps → cert-manager, kong, rabbitmq-operator → zitadel → rabbitmq, qdrant, reflector → backend services →
web apps.

---

## 3. Images and registry

Everything runs from the sandbox registry `uqhacr<env>.azurecr.io`. Images are copied there with the mirror script
and the lists in `mirroring/test/*.yaml`.

### 3.1 `ImagePullBackOff`

**Causes seen:**

- **Image not mirrored.** Mirror its list: `./mirroring/mirror-registry.sh mirroring/test/io.docker.yaml`.
- **The values and the mirror list ask for different versions.** Examples from upstream: qdrant used the
  `-unprivileged` tag while the list mirrored the plain one; RabbitMQ asked for `3.13.7-debian-12-r3` while the list
  had `4.1.3-debian-12-r1`; cert-manager images were `v1.12.2` on a `1.17.2` chart. Make the list match the values
  (the lists now carry "must match" comments).
- **The image setting is under the wrong key, so the chart default (Docker Hub) is used.** The Kong controller image
  belongs under `ingressController.image` in `kong/kong-controller.yaml`.
- **Duplicate YAML keys.** `cert-manager.yaml` defined `webhook:` and `cainjector:` twice; YAML keeps only the last,
  silently dropping the image settings.

Find every pod whose image isn't in your registry:

```bash
kubectl -n unique get pods -o jsonpath='{range .items[*]}{range .spec.containers[*]}{.image}{"\n"}{end}{end}' | sort -u | grep -v "uqhacr<env>"
```

After mirroring, delete the pod so it pulls immediately instead of waiting out the back-off.

### 3.2 Mirroring Unique images fails with `401`

**Cause:** `uniquecr.azurecr.io` (`mirroring/test/app.unique.yaml`) is private. The script needs credentials in
`SRC_USER`/`SRC_PASS`, and they must be exported (plain `read` variables don't reach the script).

```zsh
read -r "SRC_USER?uniquecr username: "; read -rs "SRC_PASS?uniquecr password: "; echo
export SRC_USER SRC_PASS
./mirroring/mirror-registry.sh mirroring/test/app.unique.yaml
```

In bash use `read -r -p "…" VAR` instead; zsh's `read -p` means something else ("no coprocess").

---

## 4. TLS and DNS

### 4.1 Certificates are not issued

**Symptoms:** `kubectl -n unique get certificate` shows `READY=False`; orders are `invalid`; `kong-gateway` can't
start (`FailedMount … kong-gateway-proxy-cert`), and `kong-controller` crash-loops because of it.

cert-manager proves domain ownership with DNS-01 records in the sandbox's Azure DNS zone. Each of these breaks it:

1. **The zone isn't delegated.** `dig NS <domain>` returns `NXDOMAIN`: the parent zone (`unique.dev`) has no NS
   records for the sandbox. Add an `external_delegations` entry with the zone's name servers in the
   `Unique-AG/infrastructure` repo (`providers/azure/unique-ag/legacy/root/00-unique.dev.yaml`). Get the name
   servers with `az network dns zone show -g <rg> -n <domain> --query nameServers`.
2. **Wrong identity or subscription in the ClusterIssuer.** `cert-manager/cluster-issuer.yaml` must use your
   subscription ID and the **kubelet** identity's client ID ([1.4](#14-hard-coded-identities-break-after-the-cluster-is-recreated)).
3. **Name servers don't match the zone.** `extraArgs` in `cert-manager/cert-manager.yaml` sets
   `--dns01-recursive-nameservers`; they must be the zone's own NS set (for example the `…-03.azure-dns…` servers).

After fixing, retry instead of waiting: `cmctl renew --all -n unique`.

---

## 5. Zitadel and login

### 5.1 `zitadel-init` fails

**Causes seen:**

- **Wrong database secret names.** `zitadel/zitadel-extra-manifests.yaml` referenced upstream's PostgreSQL server
  (`psql-<id>-*` keys). Use your server's name from Terraform.
- **The init job runs before its secrets exist.** The ExternalSecret and the `zitadel-certs` Secret are PreSync
  hooks (`argocd.argoproj.io/hook: PreSync`, weight `-1`) so they're created first.

### 5.2 scope-management PAT

**Symptoms:** scope-management fails to start or gets `UNAUTHENTICATED` from Zitadel; the chat data migration fails
because scope-management is unreachable.

**Cause:** scope-management needs the PAT of a Zitadel service user with the **instance** role IAM Owner, stored in
Key Vault as `manual-zitadel-scope-mgmt-pat`. Terraform only creates a placeholder, and a PAT from an earlier
Zitadel installation is invalid after Zitadel is reinstalled.

**Fix:** create the service user and PAT in the console, then store and restart. Step by step, including the
"only ORG_* roles in the dialog" pitfall: `tools/bruno/zitadel-setup/README.md`.

### 5.3 Zitadel IDs in the values files

Set after creating the project and app (the Bruno collection in `tools/bruno/zitadel-setup` does this through the
API and lists where each ID goes):

| Value | Where | Pitfall |
|---|---|---|
| `ZITADEL_PROJECT_ID` | web apps, backend services, assistants-core, Kong `zitadel_project_id` | Kong checks roles against it; a wrong ID means no roles |
| `ZITADEL_CLIENT_ID` | `web-apps/_all.yaml` | |
| `ZITADEL_ROOT_ORG_ID` | scope-management, ingestion | Must be an **organization** ID (Cluster IAM). The **Default settings** page shows the *instance* ID, which looks similar and is wrong here |
| `ZITADEL_ORG_ID` | `web-apps/_all.yaml` | Takes **one** org ID and restricts login to that org; `""` allows any org |

Check the IDs with `GET /admin/v1/orgs/_search` and `GET /admin/v1/instances/me` (Bruno request 01 does the
first).

Keep the PAT in Bruno's secret `pat` variable only. Ordinary environment variables are saved in plain text in the
`.bru` files and end up in Git.

---

## 6. Platform services

### 6.1 RabbitMQ connection refused

**Symptom:** `ECONNREFUSED <ip>:5672` in scope-management or chat logs.

**Cause:** the service address exists, but no RabbitMQ pod is running behind it. Here it was `ImagePullBackOff`
from a version mismatch ([3.1](#31-imagepullbackoff)). Check with
`kubectl -n unique get pods | grep rabbitmq`. Services reconnect on their own once RabbitMQ is ready; re-sync
`backend-service-chat` if its migration already failed.

### 6.2 sbx-storage PVC stays `Pending`

**Symptom:** the `sbx-storage` pod never schedules ("unbound immediate PersistentVolumeClaims"); the
`sbx-backup-shared` claim is `Pending`.

**Cause:** the StorageClass `sbx-backup-azurefile` was first created with the upstream storage account
(`uqhastoragetest`), which doesn't exist in your subscription. StorageClass parameters can't be changed, so every
sync fails with "field is immutable" and keeps the old account.

**Fix** (safe while no volume uses it): check that `uqhastorage<env>` exists and that the cluster identity has
Storage Account Contributor on it, then:

```bash
kubectl delete storageclass sbx-backup-azurefile
kubectl -n sbx delete pvc sbx-backup-shared
# sync sbx-storage in Argo CD: it recreates both and Azure Files creates the share
```

The same immutability applies to any env-specific value in a StorageClass, a Job template or other immutable fields:
fix the value in Git, delete the object, sync.

---

## 7. Applications

### 7.1 Admin Settings menu is missing entries

| Entry | Needs |
|---|---|
| Theme Editor, Banner Notification, SCIM Keys | `THEME_APP_URL: https://<domain>/theme` in `web-apps/_all.yaml` (the generic `web-app` chart doesn't derive it) |
| Feature Flags | the above plus `FEATURE_FLAG_ENABLE_FEATURE_FLAG_MANAGEMENT_UN_18150: "true"` in `test/values/_flags.yaml` |
| "Access Management" instead of "User Management" | `FEATURE_FLAG_NEW_ACCESS_CONTROL_UI_UN_11268: "true"` |
| Activity Records | the `activity-records` service, which hello-azure doesn't deploy |

Flags are served by the `configuration` service: sync `backend-service-configuration` after changing
`_flags.yaml`, sync the web apps after changing `_all.yaml`, then hard-refresh the browser.

### 7.2 Kong Manager shows no data

Kong Manager is only reachable by port-forward, and the page calls the Admin API on the same host, port 8444:

```bash
kubectl -n unique port-forward svc/kong-gateway-manager 8445:8445 &
kubectl -n unique port-forward svc/kong-gateway-admin 8444:8444
```

Open `https://localhost:8444` first and accept the self-signed certificate, then `https://localhost:8445`. It is
read-only in practice: Kong runs without a database, and its configuration comes from the HTTPRoutes and plugin
resources in Git.

---

## Health check after setup

```bash
kubectl -n unique get applications -o custom-columns=NAME:.metadata.name,SYNC:.status.sync.status,HEALTH:.status.health.status
kubectl -n unique get externalsecret            # READY=True
kubectl -n unique get certificate               # READY=True
kubectl get pods -A | grep -vE 'Running|Completed'
```
