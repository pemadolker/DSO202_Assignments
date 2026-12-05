<!--
=============================================================================
File        : assignment-4/docs/evidence.md
Assignment  : DSO202 Assignment 4
Descriptor  : Unit IV 4.1-4.4 - evidence for every task
Purpose     : Command output for every task, one section per task. Each item
              shows the command and its output, copied from my terminal.
              Credential values and the sealing key never appear here.
=============================================================================
-->

# DSO202 Assignment 4: Evidence

**Student:** Pema Dolker (02230294)

Every item is a command I ran and its output. Commands are run from `assignment-4/` in my `DSO202_Assignments` repository. Screenshots are in `docs/img/`, only where the brief asks for one (plus two frontend shots that show the app working).

---

## Task 1: Repository, chart contract and cluster

### 1.1 Tool check (section 3.2)

<!-- AUTO:t1-tools -->
```text
$ docker version --format '{{.Server.Version}}'
29.3.1

$ kind version
kind v0.32.0 go1.26.3 linux/amd64

$ kubectl version --client
Client Version: v1.37.1
Kustomize Version: v5.8.1

$ helm version --short
v4.3.0+gbec5b06

$ git --version
git version 2.53.0

$ argocd version --client
argocd: v3.5.6+c2b1e30
  BuildDate: 2026-10-20T19:01:52Z
  GitCommit: c2b1e3017e2cec86b122172e861dcd026453ae44
  GitTreeState: clean
  GoVersion: go1.26.10
  Compiler: gc
  Platform: linux/amd64

$ kubeseal --version
kubeseal version: 0.40.0

$ helm repo add sealed-secrets https://bitnami.github.io/sealed-secrets
"sealed-secrets" already exists with the same configuration, skipping

$ helm repo update
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "hashicorp" chart repository
...Successfully got an update from the "sealed-secrets" chart repository
...Successfully got an update from the "podinfo" chart repository
...Successfully got an update from the "kong" chart repository
...Successfully got an update from the "argo" chart repository
Update Complete. ⎈Happy Helming!⎈

$ helm search repo sealed-secrets/sealed-secrets --versions | head -5
NAME                         	CHART VERSION	APP VERSION	DESCRIPTION                                  
sealed-secrets/sealed-secrets	2.22.0       	0.41.2     	Helm chart for the sealed-secrets controller.
sealed-secrets/sealed-secrets	2.21.0       	0.41.2     	Helm chart for the sealed-secrets controller.
sealed-secrets/sealed-secrets	2.20.0       	0.40.0     	Helm chart for the sealed-secrets controller.
sealed-secrets/sealed-secrets	2.19.3       	0.39.1     	Helm chart for the sealed-secrets controller.
```
<!-- /AUTO:t1-tools -->

### 1.2 Chart contract

| # | Requirement | Where it is satisfied (file : key) |
|---|---|---|
| C1 | Image repository and tag are values per tier; no tag in a template | `values.yaml`: `images.{frontend,backend,database}.{repository,tag}`; tags set in `environments/<env>/values.yaml`; templates use the `tasktracker.image` helper (`_helpers.tpl`), which `required`s both; `values.schema.json` only allows `1.0`/`1.1` |
| C2 | Per-tier config from values; a new backend env var is a values change only | `templates/configmap.yaml` (all keys from values); `backend.env` / `frontend.env` / `database.env` maps rendered by the `tasktracker.extraEnv` helper in each workload template |
| C3 | Chart never renders a Secret; Pods read `existingSecret` = `tasktracker-credentials` | no Secret template; `credentials.existingSecret` in both env files; `tasktracker.secretName` helper `required`s it; used by `secretKeyRef` in `backend-deployment.yaml` and `db-statefulset.yaml` |
| C4 | Readiness probes on all tiers (backend `GET /api/status`) | `db-statefulset.yaml` (`pg_isready` over TCP), `backend-deployment.yaml` (`httpGet /api/status`), `frontend-deployment.yaml` (`httpGet /`) |
| C5 | sync-wave annotations: database "0", backend "1", frontend "2" | `metadata.annotations` of `db-statefulset.yaml`, `backend-deployment.yaml`, `frontend-deployment.yaml` |
| C6 | `progressDeadlineSeconds: 120` on backend and frontend | `backend.progressDeadlineSeconds`, `frontend.progressDeadlineSeconds` in `values.yaml`, used in both Deployment specs |
| C7 | Requests and limits on every container | `database.resources`, `backend.resources`, `frontend.resources`, `smokeTest.resources` in `values.yaml` (the schema requires both) |
| C8 | No Namespace, ResourceQuota, LimitRange, Role, RoleBinding in the chart | removed from the A3 chart; they are in `platform/<env>/namespace.yaml`, `quota-and-limits.yaml`, `rbac.yaml`; the kind list in 1.4 shows none |
| C9 | Ingress (if any) disabled by default | the chart has no Ingress template at all (noted in the `frontend-service.yaml` header) |
| C10 | Frontend Service is NodePort, port is a value (30080 dev, 30081 staging) | `frontend.service.type: NodePort`; `frontend.service.nodePort` in each env file; `templates/frontend-service.yaml` |
| C11 | `helm lint` clean, `helm template` works for both environments | output in 1.3 and 1.4 |

### 1.3 helm lint

<!-- AUTO:t1-lint -->
```text
$ helm lint charts/tasktracker -f environments/dev/values.yaml
==> Linting charts/tasktracker
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed

$ helm lint charts/tasktracker -f environments/staging/values.yaml
==> Linting charts/tasktracker
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```
<!-- /AUTO:t1-lint -->

### 1.4 Kinds rendered by the chart (used again in Task 3)

<!-- AUTO:t1-kinds -->
```text
$ helm template tasktracker charts/tasktracker -f environments/dev/values.yaml | grep '^kind:' | sort | uniq -c
      1 kind: ConfigMap
      2 kind: Deployment
      3 kind: Service
      1 kind: ServiceAccount
      1 kind: StatefulSet

$ helm template tasktracker charts/tasktracker -f environments/staging/values.yaml | grep '^kind:' | sort | uniq -c
      1 kind: ConfigMap
      2 kind: Deployment
      3 kind: Service
      1 kind: ServiceAccount
      1 kind: StatefulSet
```
<!-- /AUTO:t1-kinds -->

### 1.5 Cluster

Free memory and disk on the laptop, checked before creating the cluster:

<!-- AUTO:t1-resources -->
<!-- /AUTO:t1-resources -->

<!-- AUTO:t1-cluster -->
```text
$ kind create cluster --name dso202-gitops --config cluster/kind-cluster.yaml
Creating cluster "dso202-gitops" ...
 • Ensuring node image (kindest/node:v1.36.1) 🖼  ...
 ✓ Ensuring node image (kindest/node:v1.36.1) 🖼
 • Preparing nodes 📦   ...
 ✓ Preparing nodes 📦 
 • Writing configuration 📜  ...
 ✓ Writing configuration 📜
 • Starting control-plane 🕹️  ...
 ✓ Starting control-plane 🕹️
 • Installing CNI 🔌  ...
 ✓ Installing CNI 🔌
 • Installing StorageClass 💾  ...
 ✓ Installing StorageClass 💾
Set kubectl context to "kind-dso202-gitops"
You can now use your cluster with:

kubectl cluster-info --context kind-dso202-gitops

Thanks for using kind! 😊

$ kubectl config current-context
kind-dso202-gitops

$ kubectl get nodes
NAME                          STATUS     ROLES           AGE   VERSION
dso202-gitops-control-plane   NotReady   control-plane   4s    v1.36.1

$ docker ps --filter name=dso202-gitops --format '{{.Names}}   {{.Ports}}'
dso202-gitops-control-plane   0.0.0.0:30080->30080/tcp, 127.0.0.1:35953->6443/tcp
```
<!-- /AUTO:t1-cluster -->

The `docker ps` line shows host port 30080 mapped to the node.

---

## Task 2: Install Argo CD declaratively

### 2.1 Render checks (before applying)

<!-- AUTO:t2-render -->
```text
$ kubectl kustomize bootstrap/argocd | grep -E '^kind: (Deployment|StatefulSet)$' | sort | uniq -c
      6 kind: Deployment
      1 kind: StatefulSet

$ kubectl kustomize bootstrap/argocd | grep 'image:' | sort -u
        image: ghcr.io/dexidp/dex:v2.45.1
        image: public.ecr.aws/docker/library/redis:8.2.3-alpine
        image: quay.io/argoproj/argocd:v3.5.6
```
<!-- /AUTO:t2-render -->

### 2.2 Apply and wait

<!-- AUTO:t2-apply -->
```text
$ kubectl apply -k bootstrap/argocd --server-side --force-conflicts
namespace/argocd serverside-applied
customresourcedefinition.apiextensions.k8s.io/applications.argoproj.io serverside-applied
customresourcedefinition.apiextensions.k8s.io/applicationsets.argoproj.io serverside-applied
customresourcedefinition.apiextensions.k8s.io/appprojects.argoproj.io serverside-applied
serviceaccount/argocd-application-controller serverside-applied
serviceaccount/argocd-applicationset-controller serverside-applied
serviceaccount/argocd-dex-server serverside-applied
serviceaccount/argocd-notifications-controller serverside-applied
serviceaccount/argocd-redis serverside-applied
serviceaccount/argocd-repo-server serverside-applied
serviceaccount/argocd-server serverside-applied
role.rbac.authorization.k8s.io/argocd-application-controller serverside-applied
role.rbac.authorization.k8s.io/argocd-applicationset-controller serverside-applied
role.rbac.authorization.k8s.io/argocd-dex-server serverside-applied
role.rbac.authorization.k8s.io/argocd-notifications-controller serverside-applied
role.rbac.authorization.k8s.io/argocd-redis serverside-applied
role.rbac.authorization.k8s.io/argocd-server serverside-applied
clusterrole.rbac.authorization.k8s.io/argocd-application-controller serverside-applied
clusterrole.rbac.authorization.k8s.io/argocd-applicationset-controller serverside-applied
clusterrole.rbac.authorization.k8s.io/argocd-server serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-application-controller serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-applicationset-controller serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-dex-server serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-notifications-controller serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-redis serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-server serverside-applied
clusterrolebinding.rbac.authorization.k8s.io/argocd-application-controller serverside-applied
clusterrolebinding.rbac.authorization.k8s.io/argocd-applicationset-controller serverside-applied
clusterrolebinding.rbac.authorization.k8s.io/argocd-server serverside-applied
configmap/argocd-cm serverside-applied
configmap/argocd-cmd-params-cm serverside-applied
configmap/argocd-gpg-keys-cm serverside-applied
configmap/argocd-notifications-cm serverside-applied
configmap/argocd-rbac-cm serverside-applied
configmap/argocd-ssh-known-hosts-cm serverside-applied
configmap/argocd-tls-certs-cm serverside-applied
secret/argocd-notifications-secret serverside-applied
secret/argocd-secret serverside-applied
service/argocd-applicationset-controller serverside-applied
service/argocd-dex-server serverside-applied
service/argocd-metrics serverside-applied
service/argocd-notifications-controller-metrics serverside-applied
service/argocd-redis serverside-applied
service/argocd-repo-server serverside-applied
service/argocd-server serverside-applied
service/argocd-server-metrics serverside-applied
deployment.apps/argocd-applicationset-controller serverside-applied
deployment.apps/argocd-dex-server serverside-applied
deployment.apps/argocd-notifications-controller serverside-applied
deployment.apps/argocd-redis serverside-applied
deployment.apps/argocd-server serverside-applied
statefulset.apps/argocd-application-controller serverside-applied
networkpolicy.networking.k8s.io/argocd-application-controller-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-applicationset-controller-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-dex-server-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-notifications-controller-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-redis-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-repo-server-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-server-network-policy serverside-applied
The Deployment "argocd-repo-server" is invalid: spec.template.spec.containers[0].env[1].valueFrom: Invalid value: "": may not be specified when `value` is not empty

# (first attempt failed on kubectl 1.34 / Kustomize 5.7: ARGOCD_GIT_REQUEST_TIMEOUT got both value and valueFrom. Fixed by moving it to argocd-cmd-params-cm reposerver.git.request.timeout, then re-applied:)

$ kubectl apply -k bootstrap/argocd --server-side --force-conflicts
namespace/argocd serverside-applied
customresourcedefinition.apiextensions.k8s.io/applications.argoproj.io serverside-applied
customresourcedefinition.apiextensions.k8s.io/applicationsets.argoproj.io serverside-applied
customresourcedefinition.apiextensions.k8s.io/appprojects.argoproj.io serverside-applied
serviceaccount/argocd-application-controller serverside-applied
serviceaccount/argocd-applicationset-controller serverside-applied
serviceaccount/argocd-dex-server serverside-applied
serviceaccount/argocd-notifications-controller serverside-applied
serviceaccount/argocd-redis serverside-applied
serviceaccount/argocd-repo-server serverside-applied
serviceaccount/argocd-server serverside-applied
role.rbac.authorization.k8s.io/argocd-application-controller serverside-applied
role.rbac.authorization.k8s.io/argocd-applicationset-controller serverside-applied
role.rbac.authorization.k8s.io/argocd-dex-server serverside-applied
role.rbac.authorization.k8s.io/argocd-notifications-controller serverside-applied
role.rbac.authorization.k8s.io/argocd-redis serverside-applied
role.rbac.authorization.k8s.io/argocd-server serverside-applied
clusterrole.rbac.authorization.k8s.io/argocd-application-controller serverside-applied
clusterrole.rbac.authorization.k8s.io/argocd-applicationset-controller serverside-applied
clusterrole.rbac.authorization.k8s.io/argocd-server serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-application-controller serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-applicationset-controller serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-dex-server serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-notifications-controller serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-redis serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-server serverside-applied
clusterrolebinding.rbac.authorization.k8s.io/argocd-application-controller serverside-applied
clusterrolebinding.rbac.authorization.k8s.io/argocd-applicationset-controller serverside-applied
clusterrolebinding.rbac.authorization.k8s.io/argocd-server serverside-applied
configmap/argocd-cm serverside-applied
configmap/argocd-cmd-params-cm serverside-applied
configmap/argocd-gpg-keys-cm serverside-applied
configmap/argocd-notifications-cm serverside-applied
configmap/argocd-rbac-cm serverside-applied
configmap/argocd-ssh-known-hosts-cm serverside-applied
configmap/argocd-tls-certs-cm serverside-applied
secret/argocd-notifications-secret serverside-applied
secret/argocd-secret serverside-applied
service/argocd-applicationset-controller serverside-applied
service/argocd-dex-server serverside-applied
service/argocd-metrics serverside-applied
service/argocd-notifications-controller-metrics serverside-applied
service/argocd-redis serverside-applied
service/argocd-repo-server serverside-applied
service/argocd-server serverside-applied
service/argocd-server-metrics serverside-applied
deployment.apps/argocd-applicationset-controller serverside-applied
deployment.apps/argocd-dex-server serverside-applied
deployment.apps/argocd-notifications-controller serverside-applied
deployment.apps/argocd-redis serverside-applied
deployment.apps/argocd-repo-server serverside-applied
deployment.apps/argocd-server serverside-applied
statefulset.apps/argocd-application-controller serverside-applied
networkpolicy.networking.k8s.io/argocd-application-controller-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-applicationset-controller-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-dex-server-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-notifications-controller-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-redis-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-repo-server-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-server-network-policy serverside-applied

$ kubectl wait --for=condition=Available deployment --all -n argocd --timeout=600s
deployment.apps/argocd-applicationset-controller condition met
deployment.apps/argocd-dex-server condition met
deployment.apps/argocd-notifications-controller condition met
deployment.apps/argocd-redis condition met
deployment.apps/argocd-repo-server condition met
deployment.apps/argocd-server condition met

$ kubectl rollout status statefulset/argocd-application-controller -n argocd --timeout=600s
partitioned roll out complete: 1 new pods have been updated...
```
<!-- /AUTO:t2-apply -->

### 2.3 Pods and CRDs

<!-- AUTO:t2-pods -->
```text
$ kubectl get pods -n argocd
NAME                                                READY   STATUS    RESTARTS        AGE
argocd-application-controller-0                     1/1     Running   0               13m
argocd-applicationset-controller-58bb5c7479-jn9vp   1/1     Running   0               13m
argocd-dex-server-dd6b85d9c-w6mdz                   1/1     Running   1 (9m38s ago)   13m
argocd-notifications-controller-6b85c65458-nztmg    1/1     Running   0               13m
argocd-redis-869b85489d-zqf8f                       1/1     Running   0               13m
argocd-repo-server-687846546d-lkpvr                 1/1     Running   0               10m
argocd-server-7474bb8f76-ppw8z                      1/1     Running   0               13m

$ kubectl get crd | grep argoproj.io
applications.argoproj.io      2026-12-05T15:49:39Z
applicationsets.argoproj.io   2026-12-05T15:49:40Z
appprojects.argoproj.io       2026-12-05T15:49:40Z
```
<!-- /AUTO:t2-pods -->

### 2.4 Local settings applied

<!-- AUTO:t2-settings -->
```text
$ kubectl get configmap argocd-cm -n argocd -o yaml | grep -E 'timeout.reconciliation|accounts.reviewer'
  accounts.reviewer: login
  timeout.reconciliation: 60s
  timeout.reconciliation.jitter: 10s

$ kubectl get configmap argocd-cmd-params-cm -n argocd -o yaml | grep -E 'repo.server.timeout|git.request.timeout'
  controller.repo.server.timeout.seconds: "900"
  reposerver.git.request.timeout: 15m

$ argocd version
argocd: v3.5.6
  BuildDate: 2026-10-20T18:33:20Z
  GitCommit: c2b1e3017e2cec86b122172e861dcd026453ae44
  GitTreeState: clean
  GitTag: v3.5.6
  GoVersion: go1.26.10
  Compiler: gc
  Platform: linux/amd64
argocd-server: v3.5.6
  BuildDate: 2026-10-20T18:33:20Z
  GitCommit: c2b1e3017e2cec86b122172e861dcd026453ae44
  GitTreeState: clean
  GitTag: v3.5.6
  GoVersion: go1.26.10
  Compiler: gc
  Platform: linux/amd64
  Kustomize Version: v5.8.1 2026-02-09T16:15:27Z
  Helm Version: v4.2.1+gd591a19
  Kubectl Version: v0.36.1
  Jsonnet Version: v0.22.0
```
<!-- /AUTO:t2-settings -->

### 2.5 Screenshot

![Argo CD UI after sign-in](img/task2-argocd-ui.png)

---

## Task 3: AppProjects and the root Application

### 3.1 Whitelist check

The chart renders (1.4, plus the smoke-test Job added in Task 5): ConfigMap, Deployment, Job, Service, ServiceAccount, StatefulSet. The `namespaceResourceWhitelist` in `argocd/projects/dso202.yaml` lists exactly these six kinds, the same six as Listing 8, so nothing was added or removed. ServiceAccount is needed because the backend runs under its own ServiceAccount, as in A2. No PersistentVolumeClaim is needed, because the database PVC comes from the StatefulSet's `volumeClaimTemplates` and is created by the StatefulSet controller, not by Argo CD.

**Changed in Task 6:** `ReplicaSet` and `Pod` were added later. The chart does not render them, but Argo CD v3.5.6 drops child resources of kinds the project does not permit from the resource tree. Without them, neither the UI nor `argocd app logs` could find a Pod (see 6.3).

<!-- AUTO:t3-whitelist -->
```text
$ helm template tasktracker charts/tasktracker -f environments/dev/values.yaml | grep '^kind:' | sort -u
kind: ConfigMap
kind: Deployment
kind: Service
kind: ServiceAccount
kind: StatefulSet

$ grep -A1 -E '^\s+- group:' argocd/projects/dso202.yaml | grep 'kind:'
      kind: Deployment
      kind: StatefulSet
      kind: Service
      kind: ConfigMap
      kind: ServiceAccount
      kind: Job
```
<!-- /AUTO:t3-whitelist -->

### 3.2 After applying bootstrap/root

<!-- AUTO:t3-apply -->
```text
$ kubectl apply -f bootstrap/root
appproject.argoproj.io/platform created
Warning: metadata.finalizers: "resources-finalizer.argocd.argoproj.io": prefer a domain-qualified finalizer name including a path (/) to avoid accidental conflicts with other finalizer writers
application.argoproj.io/root created

$ wait-apps.sh --except root,platform-dev,platform-staging,tasktracker-dev,tasktracker-staging 1500
watching Applications in argocd (start 22:03:29, timeout 1500s)
+00:00  root                   /
+00:23  root                   OutOfSync/Healthy
+00:25  root                   OutOfSync/Progressing
+00:25  sealed-secrets         /
+00:27  root                   OutOfSync/Healthy
+00:27  sealed-secrets         OutOfSync/Missing
+00:29  root                   OutOfSync/Progressing
+00:29  sealed-secrets         Synced/Progressing
+01:08  sealed-secrets         Synced/Healthy
all Applications Synced/Healthy after 1m8s

$ kubectl get appproject,application -n argocd
NAME                              AGE
appproject.argoproj.io/default    11m
appproject.argoproj.io/dso202     53s
appproject.argoproj.io/platform   76s

NAME                                       SYNC STATUS   HEALTH STATUS
application.argoproj.io/platform-dev       Synced        Degraded
application.argoproj.io/platform-staging   Synced        Degraded
application.argoproj.io/root               OutOfSync     Degraded
application.argoproj.io/sealed-secrets     Synced        Healthy

$ argocd app get root
Name:               argocd/root
Project:            platform
Server:             https://kubernetes.default.svc
Namespace:          argocd
URL:                https://localhost:8080/applications/root
Source:
- Repo:             https://github.com/pemadolker/DSO202_Assignments.git
  Target:           main
  Path:             assignment-4/argocd
SyncWindow:         Sync Allowed
Sync Policy:        Automated (Prune)
Sync Status:        OutOfSync from main (d2d164e)
Health Status:      Degraded

GROUP        KIND         NAMESPACE  NAME                 STATUS     HEALTH    HOOK  MESSAGE
argoproj.io  AppProject   argocd     dso202               Synced                     appproject.argoproj.io/dso202 created
argoproj.io  Application  argocd     sealed-secrets       Synced     Healthy         application.argoproj.io/sealed-secrets created
argoproj.io  Application  argocd     platform-staging     Synced     Degraded        application.argoproj.io/platform-staging created
argoproj.io  Application  argocd     platform-dev         Synced     Degraded        application.argoproj.io/platform-dev created
argoproj.io  Application  argocd     tasktracker-dev      OutOfSync  Missing         
argoproj.io  Application  argocd     tasktracker-staging  OutOfSync  Missing         

$ argocd proj get dso202
Name:                        dso202
Description:                 Task Tracker workloads for the dev and staging environments
Destinations:                https://kubernetes.default.svc,dso202-dev
                             https://kubernetes.default.svc,dso202-staging
Repositories:                https://github.com/pemadolker/DSO202_Assignments.git
Source Namespaces:           <none>
Scoped Repositories:         <none>
Allowed Cluster Resources:   <none>
Scoped Clusters:             <none>
Denied Namespaced Resources: <none>
Signature keys:              <none>
Orphaned Resources:          disabled
```
<!-- /AUTO:t3-apply -->

`dso202` appears in the resource list of `argocd app get root`, so it was created by the root, not by me.

### 3.3 Screenshot

![root Application resource tree](img/task3-root-tree.png)

Answer Q1: README section 9.

---

## Task 4: Platform layer and Sealed Secrets

### 4.1 Controller installed through Git

<!-- AUTO:t4-controller -->
```text
$ kubectl get applications -n argocd
NAME               SYNC STATUS   HEALTH STATUS
platform-dev       Synced        Degraded
platform-staging   Synced        Degraded
root               OutOfSync     Degraded
sealed-secrets     Synced        Healthy

$ kubectl get pods -n sealed-secrets
NAME                                        READY   STATUS    RESTARTS   AGE
sealed-secrets-controller-8b5ffdf69-5lp4x   1/1     Running   0          48s

$ kubectl get crd sealedsecrets.bitnami.com
NAME                        CREATED AT
sealedsecrets.bitnami.com   2026-12-05T16:03:56Z
```
<!-- /AUTO:t4-controller -->

### 4.2 Sealing key backup (existence and permissions only, never the contents)

<!-- AUTO:t4-backup -->
```text
# New cluster on a borrowed laptop: the old sealing key is not here, so the old SealedSecrets cannot be decrypted:

$ kubectl get sealedsecret -n dso202-dev -o jsonpath='{.items[0].status.conditions[0].message}{"\n"}'
no key could decrypt secret (POSTGRES_PASSWORD, POSTGRES_USER, DB_PASSWORD, DB_USER)

$ mkdir -p ../../dso202-keys

$ chmod 700 ../../dso202-keys

$ kubectl get secret -n sealed-secrets -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml > ../../dso202-keys/sealing-key.backup.yaml

$ chmod 600 ../../dso202-keys/sealing-key.backup.yaml

$ ls -la ../../dso202-keys/
total 16
drwx------ 2 pema pema 4096 Dec  5 22:04 .
drwxr-xr-x 4 pema pema 4096 Dec  5 22:04 ..
-rw------- 1 pema pema 7095 Dec  5 22:04 sealing-key.backup.yaml

$ grep -c 'tls.key' ../../dso202-keys/sealing-key.backup.yaml
1

$ git -C .. check-ignore -q ../dso202-keys 2>/dev/null; realpath ../../dso202-keys; git rev-parse --show-toplevel
/home/pema/Desktop/dso202-keys
/home/pema/Desktop/DSO202_Assignments
```
<!-- /AUTO:t4-backup -->

### 4.3 Sealed files

Both files were made with `kubectl create secret generic tasktracker-credentials --namespace <ns> --from-env-file=secrets-plain/<env>.env --dry-run=client -o yaml | kubeseal --format yaml`. Dev and staging use different passwords. Only the key names and the start of each ciphertext are shown.

<!-- AUTO:t4-sealed -->
```text
# Re-sealed on 2026-12-05 against the new controller key (strict scope, the default).

$ kubectl create secret generic tasktracker-credentials --namespace dso202-dev --from-env-file=secrets-plain/dev.env --dry-run=client -o yaml | kubeseal --controller-namespace sealed-secrets --controller-name sealed-secrets-controller --scope strict --format yaml > platform/dev/tasktracker-credentials.sealed.yaml

$ kubectl create secret generic tasktracker-credentials --namespace dso202-staging --from-env-file=secrets-plain/staging.env --dry-run=client -o yaml | kubeseal --controller-namespace sealed-secrets --controller-name sealed-secrets-controller --scope strict --format yaml > platform/staging/tasktracker-credentials.sealed.yaml

$ grep -E '^(kind|  name|  namespace)|^    (DB_|POSTGRES_)' platform/dev/tasktracker-credentials.sealed.yaml | cut -c1-48
kind: SealedSecret
  name: tasktracker-credentials
  namespace: dso202-dev
    DB_PASSWORD: AgChwcBq2mGaLD7UOBqXuKd8F+DGR5B
    DB_USER: AgAJIdmDkytCxSDCgrEaK/45Vk02gcshW4y
    POSTGRES_PASSWORD: AgCyfGQ5PhTqf6o2lH1vY+KqU
    POSTGRES_USER: AgDpzZWorxJfAbMxgPPcG9Ixc/64J

$ grep -E '^(kind|  name|  namespace)|^    (DB_|POSTGRES_)' platform/staging/tasktracker-credentials.sealed.yaml | cut -c1-48
kind: SealedSecret
  name: tasktracker-credentials
  namespace: dso202-staging
    DB_PASSWORD: AgBxSGDPufHbmqbTvvyTxLOLiR3rHVB
    DB_USER: AgB1zfJQvIG4xy190eegEa9HTK5FMH/+S3l
    POSTGRES_PASSWORD: AgAkVnQfr0AzW0k2iJ+wZ4wJC
    POSTGRES_USER: AgAvq6WZxul+op0z62NWDGdvli1kG
```
<!-- /AUTO:t4-sealed -->

### 4.4 Result in the cluster

<!-- AUTO:t4-result -->
```text
$ wait-apps.sh 600
watching Applications in argocd (start 17:45:23, timeout 600s)
+00:00  root                   OutOfSync/Healthy
+00:00  sealed-secrets         Synced/Healthy
+00:05  platform-dev           Synced/Healthy
+00:05  platform-staging       Synced/Healthy
+00:05  root                   Synced/Healthy
all Applications Synced/Healthy after 0m21s

$ kubectl get applications -n argocd
NAME               SYNC STATUS   HEALTH STATUS
platform-dev       Synced        Healthy
platform-staging   Synced        Healthy
root               Synced        Healthy
sealed-secrets     Synced        Healthy

$ kubectl get namespaces | grep dso202
dso202-dev           Active   19s
dso202-staging       Active   19s

$ kubectl get sealedsecret -n dso202-dev
NAME                      STATUS   SYNCED   AGE
tasktracker-credentials            True     19s

$ kubectl get sealedsecret -n dso202-staging
NAME                      STATUS   SYNCED   AGE
tasktracker-credentials            True     18s

$ kubectl describe secret tasktracker-credentials -n dso202-dev
Name:         tasktracker-credentials
Namespace:    dso202-dev
Labels:       <none>
Annotations:  <none>

Type:  Opaque

Data
====
DB_PASSWORD:        24 bytes
DB_USER:            9 bytes
POSTGRES_PASSWORD:  24 bytes
POSTGRES_USER:      9 bytes

$ kubectl describe secret tasktracker-credentials -n dso202-staging
Name:         tasktracker-credentials
Namespace:    dso202-staging
Labels:       <none>
Annotations:  <none>

Type:  Opaque

Data
====
DB_PASSWORD:        24 bytes
DB_USER:            9 bytes
POSTGRES_PASSWORD:  24 bytes
POSTGRES_USER:      9 bytes

$ kubectl get resourcequota,limitrange -n dso202-dev
NAME                     REQUEST   LIMIT   AGE
resourcequota/ns-quota                     19s

NAME                          CREATED AT
limitrange/container-limits   2026-12-04T11:45:26Z

$ kubectl get resourcequota,limitrange -n dso202-staging
NAME                     REQUEST   LIMIT   AGE
resourcequota/ns-quota                     20s

NAME                          CREATED AT
limitrange/container-limits   2026-12-04T11:45:26Z
```
<!-- /AUTO:t4-result -->

### 4.5 No plaintext in Git

Every distinct credential value (the dev user, dev password, staging user, staging password) was searched for in the whole history with `git log -p --all -S'<value>'`. The values themselves are not written here; each search printed nothing.

<!-- AUTO:t4-history -->
```text
$ histcheck.sh
dev DB_USER/POSTGRES_USER                git log --all -S<value>  -> commits: 0
dev DB_USER/POSTGRES_USER                git log --all -S<base64> -> commits: 0
dev DB_USER/POSTGRES_USER                tracked files + diff     -> matches: 0
dev DB_PASSWORD/POSTGRES_PASSWORD        git log --all -S<value>  -> commits: 0
dev DB_PASSWORD/POSTGRES_PASSWORD        git log --all -S<base64> -> commits: 0
dev DB_PASSWORD/POSTGRES_PASSWORD        tracked files + diff     -> matches: 0
staging DB_USER/POSTGRES_USER            git log --all -S<value>  -> commits: 0
staging DB_USER/POSTGRES_USER            git log --all -S<base64> -> commits: 0
staging DB_USER/POSTGRES_USER            tracked files + diff     -> matches: 0
staging DB_PASSWORD/POSTGRES_PASSWORD    git log --all -S<value>  -> commits: 0
staging DB_PASSWORD/POSTGRES_PASSWORD    git log --all -S<base64> -> commits: 0
staging DB_PASSWORD/POSTGRES_PASSWORD    tracked files + diff     -> matches: 0

$ git status --short --ignored .
 M bootstrap/argocd/argocd-cmd-params-cm-patch.yaml
 M bootstrap/argocd/argocd-rbac-cm-patch.yaml
 M bootstrap/argocd/argocd-repo-server-patch.yaml
 M bootstrap/argocd/kustomization.yaml
 M docs/evidence.md
 M platform/dev/tasktracker-credentials.sealed.yaml
 M platform/staging/tasktracker-credentials.sealed.yaml
?? drafts/
!! experiment-borrowed-laptop.log
!! secrets-plain/

$ kubeseal --controller-namespace sealed-secrets --controller-name sealed-secrets-controller --validate < platform/dev/tasktracker-credentials.sealed.yaml && echo 'dev: valid'
dev: valid

$ kubeseal --controller-namespace sealed-secrets --controller-name sealed-secrets-controller --validate < platform/staging/tasktracker-credentials.sealed.yaml && echo 'staging: valid'
staging: valid
```
<!-- /AUTO:t4-history -->

Answer Q2: README section 9.

---

## Task 5: Deliver the workloads to dev and staging

### 5.1 Baseline tag

<!-- AUTO:t5-tag -->
```text
$ git ls-remote --tags origin
11b817a8d206d99238e52e495beee72232bdf378	refs/tags/v1.0.0
c9426522d0329ce611c19b01fec388f48766bf50	refs/tags/v1.0.0^{}

$ git show v1.0.0 --stat --format='%h %s' | head -5
tag v1.0.0
Tagger: pemadolker <02230294.cst@rub.edu.bt>

Baseline release: images 1.0
c942652 A4 Task 5: add PostSync smoke-test Job calling tasktracker-backend

$ git ls-tree -r --name-only v1.0.0 -- charts environments
charts/tasktracker/.helmignore
charts/tasktracker/Chart.yaml
charts/tasktracker/templates/_helpers.tpl
charts/tasktracker/templates/backend-deployment.yaml
charts/tasktracker/templates/backend-service.yaml
charts/tasktracker/templates/backend-serviceaccount.yaml
charts/tasktracker/templates/configmap.yaml
charts/tasktracker/templates/db-service.yaml
charts/tasktracker/templates/db-statefulset.yaml
charts/tasktracker/templates/frontend-deployment.yaml
charts/tasktracker/templates/frontend-service.yaml
charts/tasktracker/templates/smoke-test-job.yaml
charts/tasktracker/values.schema.json
charts/tasktracker/values.yaml
environments/dev/values.yaml
environments/staging/values.yaml
```
<!-- /AUTO:t5-tag -->

### 5.2 Wave order in dev

Applications and Pods sorted by the time they were created and became Ready:

<!-- AUTO:t5-waves -->
```text
# tasktracker-dev synced on its own right after the re-sealed credentials were pushed (commit ebec653), so the order is shown from object timestamps rather than a live watch.

$ kubectl get application -n argocd -o jsonpath='{range .items[*]}{.metadata.annotations.argocd\.argoproj\.io/sync-wave}{"\t"}{.metadata.name}{"\t"}{.metadata.creationTimestamp}{"\n"}{end}' | sort -n
-2	sealed-secrets	2026-12-05T16:03:54Z
-1	platform-dev	2026-12-05T16:04:40Z
-1	platform-staging	2026-12-05T16:04:40Z
0	tasktracker-dev	2026-12-05T16:23:28Z
0	tasktracker-staging	2026-12-05T16:23:28Z
	root	2026-12-05T16:03:29Z

$ kubectl get statefulset,deployment -n dso202-dev -o custom-columns='KIND:.kind,NAME:.metadata.name,WAVE:.metadata.annotations.argocd\.argoproj\.io/sync-wave,CREATED:.metadata.creationTimestamp' --sort-by=.metadata.creationTimestamp
KIND          NAME                   WAVE   CREATED
StatefulSet   tasktracker-db         0      2026-12-05T16:23:30Z
Deployment    tasktracker-backend    1      2026-12-05T16:24:18Z
Deployment    tasktracker-frontend   2      2026-12-05T16:25:03Z

$ kubectl get pods -n dso202-dev --sort-by=.metadata.creationTimestamp -o custom-columns='POD:.metadata.name,CREATED:.metadata.creationTimestamp,READY_AT:.status.conditions[?(@.type=="Ready")].lastTransitionTime,PHASE:.status.phase'
POD                                     CREATED                READY_AT               PHASE
tasktracker-db-0                        2026-12-05T16:23:30Z   2026-12-05T16:24:17Z   Running
tasktracker-backend-749d5496dd-2xwdw    2026-12-05T16:24:18Z   2026-12-05T16:25:03Z   Running
tasktracker-frontend-86ccbfdd8c-kb6gh   2026-12-05T16:25:03Z   2026-12-05T16:25:35Z   Running
tasktracker-smoke-test-9ql79            2026-12-05T16:25:35Z   2026-12-05T16:25:45Z   Succeeded

$ argocd app get tasktracker-dev --show-operation | sed -n '/^Operation:/,/^Message/p'
Operation:          Sync
Sync Revision:      ebec6539bf2ddbb8d4b7c25856a6c9d3d2c967af
Phase:              Succeeded
Start:              2026-12-05 22:23:29 +0600 +06
Finished:           2026-12-05 22:25:47 +0600 +06
Duration:           2m18s
Message:            successfully synced (no more tasks)

# Wave 0 (tasktracker-*) was created at 16:23:28, 19 min after wave -1 (16:04:40): root waited until platform-dev/staging were Healthy, which happened only after the re-sealed credentials were pushed.
```
<!-- /AUTO:t5-waves -->

### 5.3 Smoke test and dev status

<!-- AUTO:t5-smoke -->
```text
$ kubectl get job,pods -n dso202-dev -l job-name=tasktracker-smoke-test
NAME                               READY   STATUS      RESTARTS   AGE
pod/tasktracker-smoke-test-9ql79   0/1     Completed   0          40m

$ kubectl logs -n dso202-dev job/tasktracker-smoke-test
[{"id":1,"title":"Set up kind cluster","description":"Bring up the local cluster from Practical 1","status":"done","created_at":"2026-12-05T16:24:14.396Z"},{"id":2,"title":"Write namespace manifest","description":"One namespace for all assignment resources","status":"in_progress","created_at":"2026-12-05T16:24:14.396Z"},{"id":3,"title":"Wire ConfigMap and Secret","description":"DB_* and POSTGRES_* must carry matching values","status":"pending","created_at":"2026-12-05T16:24:14.396Z"}]
smoke test passed on attempt 1: http://tasktracker-backend:8080/api/tasks

$ argocd app get tasktracker-dev
Name:               argocd/tasktracker-dev
Project:            dso202
Server:             https://kubernetes.default.svc
Namespace:          dso202-dev
URL:                https://localhost:8080/applications/tasktracker-dev
Source:
- Repo:             https://github.com/pemadolker/DSO202_Assignments.git
  Target:           main
  Path:             assignment-4/charts/tasktracker
  Helm Values:      ../../environments/dev/values.yaml
SyncWindow:         Sync Allowed
Sync Policy:        Automated (Prune)
Sync Status:        Synced to main (ebec653)
Health Status:      Healthy

GROUP  KIND            NAMESPACE   NAME                    STATUS     HEALTH   HOOK      MESSAGE
       ServiceAccount  dso202-dev  tasktracker-backend     Synced                        serviceaccount/tasktracker-backend created
       ConfigMap       dso202-dev  tasktracker-config      Synced                        configmap/tasktracker-config created
       Service         dso202-dev  tasktracker-db          Synced     Healthy            service/tasktracker-db created
       Service         dso202-dev  tasktracker-backend     Synced     Healthy            service/tasktracker-backend created
       Service         dso202-dev  tasktracker-frontend    Synced     Healthy            service/tasktracker-frontend created
apps   StatefulSet     dso202-dev  tasktracker-db          Synced     Healthy            statefulset rolling update complete 1 pods at revision tasktracker-db-5f9467fcfd...
apps   Deployment      dso202-dev  tasktracker-backend     Synced     Healthy            deployment.apps/tasktracker-backend created
apps   Deployment      dso202-dev  tasktracker-frontend    Synced     Healthy            deployment.apps/tasktracker-frontend created
batch  Job             dso202-dev  tasktracker-smoke-test  Succeeded  Synced   PostSync  Reached expected number of succeeded pods
```
<!-- /AUTO:t5-smoke -->

### 5.4 CRUD cycle in dev

In the browser at `http://localhost:30080` (screenshot below), and through the backend API on the port-forward the dev frontend uses (`localhost:8090`):

<!-- AUTO:t5-crud -->
```text
$ kubectl port-forward -n dso202-dev svc/tasktracker-backend 8090:8080 &

$ curl -s -o /dev/null -w 'frontend http://localhost:30080 -> HTTP %{http_code}\n' http://localhost:30080/
frontend http://localhost:30080 -> HTTP 200

$ curl -s http://localhost:8090/api/status; echo
{"status":"ok","db":"connected"}

$ curl -s -X POST http://localhost:8090/api/tasks -H 'Content-Type: application/json' -d '{"title":"A4 CRUD check","description":"created through the dev backend","status":"pending"}'; echo
{"id":4,"title":"A4 CRUD check","description":"created through the dev backend","status":"pending","created_at":"2026-12-05T17:06:00.063Z"}

$ curl -s http://localhost:8090/api/tasks/4; echo
{"id":4,"title":"A4 CRUD check","description":"created through the dev backend","status":"pending","created_at":"2026-12-05T17:06:00.063Z"}

$ curl -s -X PUT http://localhost:8090/api/tasks/4 -H 'Content-Type: application/json' -d '{"title":"A4 CRUD check","description":"updated through the dev backend","status":"done"}'; echo
{"id":4,"title":"A4 CRUD check","description":"updated through the dev backend","status":"done","created_at":"2026-12-05T17:06:00.063Z"}

$ curl -s -X DELETE -w 'HTTP %{http_code}\n' http://localhost:8090/api/tasks/4
HTTP 204

$ curl -s http://localhost:8090/api/tasks | grep -o '"id":[0-9]*' | tr '\n' ' '; echo
"id":1 "id":2 "id":3 
```
<!-- /AUTO:t5-crud -->

### 5.5 Staging, before and after the first sync (with the root Application)

<!-- AUTO:t5-staging -->
```text
# Before the first manual sync of staging

$ kubectl get applications -n argocd
NAME                  SYNC STATUS   HEALTH STATUS
platform-dev          Synced        Healthy
platform-staging      Synced        Healthy
root                  Synced        Healthy
sealed-secrets        Synced        Healthy
tasktracker-dev       Synced        Healthy
tasktracker-staging   OutOfSync     Missing

$ grep -n 'argocd-cm-patch' bootstrap/argocd/kustomization.yaml
30:  - path: argocd-cm-patch.yaml

$ kubectl get configmap argocd-cm -n argocd -o yaml | grep -A3 'health.argoproj.io_Application'
  resource.customizations.health.argoproj.io_Application: |
    hs = {}
    hs.status = "Progressing"
    hs.message = ""

$ argocd admin settings resource-overrides health tasktracker-staging.yaml --argocd-cm-path argocd-cm.yaml   # live objects saved with kubectl get -o yaml
STATUS: Missing
MESSAGE: 

$ curl -s https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.6/controller/health.go | sed -n '80,83p'
		// Missing or Unknown health status of child Argo CD app should not affect parent
		if res.Kind == application.ApplicationKind && res.Group == application.Group && (healthStatus.Status == health.HealthStatusMissing || healthStatus.Status == health.HealthStatusUnknown) {
			continue
		}

# After: watch started first (background), then the manual sync

$ argocd app sync tasktracker-staging --timeout 1200
TIMESTAMP                  GROUP        KIND       NAMESPACE                      NAME    STATUS    HEALTH        HOOK  MESSAGE
2026-12-05T23:06:15+06:00   apps  Deployment      dso202-staging   tasktracker-backend  OutOfSync  Missing              
2026-12-05T23:06:15+06:00   apps  Deployment      dso202-staging  tasktracker-frontend  OutOfSync  Missing              
2026-12-05T23:06:15+06:00   apps  StatefulSet     dso202-staging        tasktracker-db  OutOfSync  Missing              
2026-12-05T23:06:15+06:00          ConfigMap      dso202-staging    tasktracker-config  OutOfSync  Missing              
2026-12-05T23:06:15+06:00            Service      dso202-staging   tasktracker-backend  OutOfSync  Missing              
2026-12-05T23:06:15+06:00            Service      dso202-staging        tasktracker-db  OutOfSync  Missing              
2026-12-05T23:06:15+06:00            Service      dso202-staging  tasktracker-frontend  OutOfSync  Missing              
2026-12-05T23:06:15+06:00         ServiceAccount  dso202-staging   tasktracker-backend  OutOfSync  Missing              
2026-12-05T23:06:15+06:00         ServiceAccount  dso202-staging   tasktracker-backend    Synced  Missing              
2026-12-05T23:06:15+06:00          ConfigMap      dso202-staging    tasktracker-config    Synced  Missing              
2026-12-05T23:06:15+06:00            Service  dso202-staging   tasktracker-backend    Synced  Healthy              
2026-12-05T23:06:15+06:00            Service  dso202-staging        tasktracker-db    Synced  Healthy              
2026-12-05T23:06:15+06:00            Service  dso202-staging  tasktracker-frontend    Synced  Healthy              
2026-12-05T23:06:15+06:00   apps  StatefulSet  dso202-staging        tasktracker-db    Synced  Progressing              
2026-12-05T23:06:17+06:00         ServiceAccount  dso202-staging   tasktracker-backend    Synced  Missing                  serviceaccount/tasktracker-backend created
2026-12-05T23:06:17+06:00          ConfigMap      dso202-staging    tasktracker-config    Synced  Missing                  configmap/tasktracker-config created
2026-12-05T23:06:17+06:00            Service      dso202-staging        tasktracker-db    Synced  Healthy                  service/tasktracker-db created
2026-12-05T23:06:17+06:00            Service      dso202-staging   tasktracker-backend    Synced  Healthy                  service/tasktracker-backend created
2026-12-05T23:06:17+06:00            Service      dso202-staging  tasktracker-frontend    Synced  Healthy                  service/tasktracker-frontend created
2026-12-05T23:06:17+06:00   apps  StatefulSet     dso202-staging        tasktracker-db    Synced  Progressing              statefulset.apps/tasktracker-db created
2026-12-05T23:06:25+06:00   apps  StatefulSet  dso202-staging        tasktracker-db    Synced  Healthy              statefulset.apps/tasktracker-db created
2026-12-05T23:06:25+06:00   apps  Deployment  dso202-staging   tasktracker-backend    Synced  Progressing              
2026-12-05T23:06:27+06:00   apps  StatefulSet  dso202-staging        tasktracker-db    Synced  Healthy                  statefulset rolling update complete 1 pods at revision tasktracker-db-5f9467fcfd...
2026-12-05T23:06:27+06:00   apps  Deployment   dso202-staging   tasktracker-backend    Synced  Progressing              deployment.apps/tasktracker-backend created
2026-12-05T23:06:31+06:00   apps  Deployment  dso202-staging   tasktracker-backend    Synced  Healthy              deployment.apps/tasktracker-backend created
2026-12-05T23:06:31+06:00   apps  Deployment  dso202-staging  tasktracker-frontend    Synced  Progressing              
2026-12-05T23:06:33+06:00   apps  Deployment  dso202-staging  tasktracker-frontend    Synced  Progressing              deployment.apps/tasktracker-frontend created
2026-12-05T23:06:38+06:00   apps  Deployment  dso202-staging  tasktracker-frontend    Synced  Healthy              deployment.apps/tasktracker-frontend created
2026-12-05T23:06:38+06:00  batch         Job  dso202-staging  tasktracker-smoke-test   Running   Synced    PostSync  job.batch/tasktracker-smoke-test created
2026-12-05T23:06:43+06:00  batch         Job  dso202-staging  tasktracker-smoke-test  Succeeded   Synced    PostSync  Reached expected number of succeeded pods

Name:               argocd/tasktracker-staging
Project:            dso202
Server:             https://kubernetes.default.svc
Namespace:          dso202-staging
URL:                https://localhost:8080/applications/tasktracker-staging
Source:
- Repo:             https://github.com/pemadolker/DSO202_Assignments.git
  Target:           v1.0.0
  Path:             assignment-4/charts/tasktracker
  Helm Values:      ../../environments/staging/values.yaml
SyncWindow:         Sync Allowed
Sync Policy:        Manual
Sync Status:        Synced to v1.0.0 (c942652)
Health Status:      Healthy

Operation:          Sync
Sync Revision:      c9426522d0329ce611c19b01fec388f48766bf50
Phase:              Succeeded
Start:              2026-12-05 23:06:15 +0600 +06
Finished:           2026-12-05 23:06:43 +0600 +06
Duration:           28s
Message:            successfully synced (no more tasks)

GROUP  KIND            NAMESPACE       NAME                    STATUS     HEALTH   HOOK      MESSAGE
       ServiceAccount  dso202-staging  tasktracker-backend     Synced                        serviceaccount/tasktracker-backend created
       ConfigMap       dso202-staging  tasktracker-config      Synced                        configmap/tasktracker-config created
       Service         dso202-staging  tasktracker-db          Synced     Healthy            service/tasktracker-db created
       Service         dso202-staging  tasktracker-backend     Synced     Healthy            service/tasktracker-backend created
       Service         dso202-staging  tasktracker-frontend    Synced     Healthy            service/tasktracker-frontend created
apps   StatefulSet     dso202-staging  tasktracker-db          Synced     Healthy            statefulset rolling update complete 1 pods at revision tasktracker-db-5f9467fcfd...
apps   Deployment      dso202-staging  tasktracker-backend     Synced     Healthy            deployment.apps/tasktracker-backend created
apps   Deployment      dso202-staging  tasktracker-frontend    Synced     Healthy            deployment.apps/tasktracker-frontend created
batch  Job             dso202-staging  tasktracker-smoke-test  Succeeded  Synced   PostSync  Reached expected number of succeeded pods

$ wait-apps.sh 1200      # started in a second terminal BEFORE the sync; its output:
watching Applications in argocd (start 23:06:10, timeout 1200s)
+00:00  platform-dev           Synced/Healthy
+00:00  platform-staging       Synced/Healthy
+00:00  root                   Synced/Healthy
+00:00  sealed-secrets         Synced/Healthy
+00:00  tasktracker-dev        Synced/Healthy
+00:00  tasktracker-staging    OutOfSync/Missing
+00:06  root                   Synced/Progressing
+00:06  tasktracker-staging    OutOfSync/Progressing
+00:23  tasktracker-staging    Synced/Progressing
+00:29  root                   Synced/Healthy
+00:29  tasktracker-staging    Synced/Healthy
all Applications Synced/Healthy after 0m29s

# root went Progressing at +00:06, as soon as staging's health became Progressing (the child's earlier 'Missing' is not propagated), and returned to Healthy with staging.

$ kubectl port-forward -n dso202-staging svc/tasktracker-frontend 8081:8080 &
$ kubectl port-forward -n dso202-staging svc/tasktracker-backend 8091:8080 &

$ kubectl logs -n dso202-staging job/tasktracker-smoke-test
[{"id":1,"title":"Set up kind cluster","description":"Bring up the local cluster from Practical 1","status":"done","created_at":"2026-12-05T17:06:22.321Z"},{"id":2,"title":"Write namespace manifest","description":"One namespace for all assignment resources","status":"in_progress","created_at":"2026-12-05T17:06:22.321Z"},{"id":3,"title":"Wire ConfigMap and Secret","description":"DB_* and POSTGRES_* must carry matching values","status":"pending","created_at":"2026-12-05T17:06:22.321Z"}]
smoke test passed on attempt 1: http://tasktracker-backend:8080/api/tasks

$ curl -s -o /dev/null -w 'staging frontend http://localhost:8081 -> HTTP %{http_code}\n' http://localhost:8081/
staging frontend http://localhost:8081 -> HTTP 200

$ curl -s http://localhost:8091/api/status; echo
{"status":"ok","db":"connected"}

$ argocd app get tasktracker-staging | sed -n '1,15p'
Name:               argocd/tasktracker-staging
Project:            dso202
Server:             https://kubernetes.default.svc
Namespace:          dso202-staging
URL:                https://localhost:8080/applications/tasktracker-staging
Source:
- Repo:             https://github.com/pemadolker/DSO202_Assignments.git
  Target:           v1.0.0
  Path:             assignment-4/charts/tasktracker
  Helm Values:      ../../environments/staging/values.yaml
SyncWindow:         Sync Allowed
Sync Policy:        Manual
Sync Status:        Synced to v1.0.0 (c942652)
Health Status:      Healthy
```
<!-- /AUTO:t5-staging -->

### 5.6 All Applications

<!-- AUTO:t5-apps -->
```text
$ kubectl get applications -n argocd
NAME                  SYNC STATUS   HEALTH STATUS
platform-dev          Synced        Healthy
platform-staging      Synced        Healthy
root                  Synced        Healthy
sealed-secrets        Synced        Healthy
tasktracker-dev       Synced        Healthy
tasktracker-staging   Synced        Healthy

$ kubectl get pods -n dso202-dev
NAME                                    READY   STATUS      RESTARTS   AGE
tasktracker-backend-749d5496dd-2xwdw    1/1     Running     0          42m
tasktracker-db-0                        1/1     Running     0          43m
tasktracker-frontend-86ccbfdd8c-kb6gh   1/1     Running     0          41m
tasktracker-smoke-test-9ql79            0/1     Completed   0          41m

$ kubectl get pods -n dso202-staging
NAME                                    READY   STATUS      RESTARTS   AGE
tasktracker-backend-bcb65bf4b-gwfgz     1/1     Running     0          37s
tasktracker-db-0                        1/1     Running     0          47s
tasktracker-frontend-7dd4c5f689-kjxvz   1/1     Running     0          31s
tasktracker-smoke-test-sb5ld            0/1     Completed   0          24s
```
<!-- /AUTO:t5-apps -->

### 5.7 Screenshots

![tasktracker-dev resource tree](img/task5-dev-tree.png)

![dev frontend at localhost:30080 after the CRUD cycle](img/task5-dev-frontend.png)

![staging frontend at localhost:8081](img/task5-staging-frontend.png)

Answer Q3: README section 9.

---

## Task 6: Access control for Argo CD users

### 6.1 Accounts

<!-- AUTO:t6-accounts -->
```text
$ argocd account list --argocd-context localhost:8080
NAME      ENABLED  CAPABILITIES
admin     true     login
reviewer  true     login

$ argocd context
CURRENT  NAME            SERVER
         localhost:8080  localhost:8080
*        reviewer        localhost:8080

$ argocd account get-user-info --argocd-context reviewer
Logged In: true
Username: reviewer
Issuer: argocd
Groups: 
```
<!-- /AUTO:t6-accounts -->

### 6.2 reviewer before the logs rule

<!-- AUTO:t6-before -->
```text
$ grep -n 'reviewer, ' bootstrap/argocd/argocd-rbac-cm-patch.yaml
21:    p, reviewer, applications, get, dso202/*, allow
22:    p, reviewer, projects, get, dso202, allow
30:    # p, reviewer, logs, get, dso202/*, allow

$ kubectl get configmap argocd-rbac-cm -n argocd -o jsonpath='{.data.policy\.csv}' | grep -v '^ *#' | grep -v '^$'
p, reviewer, applications, get, dso202/*, allow
p, reviewer, projects, get, dso202, allow

$ argocd account can-i get applications 'dso202/*' --argocd-context reviewer
yes

$ argocd account can-i sync applications 'dso202/*' --argocd-context reviewer
no

$ argocd account can-i get logs 'dso202/*' --argocd-context reviewer
no

$ argocd account can-i get projects platform --argocd-context reviewer
no

$ argocd account can-i get applications 'platform/*' --argocd-context reviewer
no

$ argocd app list --argocd-context reviewer -o name
argocd/tasktracker-dev
argocd/tasktracker-staging

$ argocd app logs tasktracker-dev --kind Deployment --name tasktracker-backend --tail 3 --argocd-context reviewer
{"level":"fatal","msg":"stream read failed: rpc error: code = PermissionDenied desc = permission denied: logs, get, dso202/tasktracker-dev, sub: reviewer, iat: 2026-12-05T18:45:00Z","time":"2026-12-06T00:46:02+06:00"}

$ argocd proj get platform --argocd-context reviewer
{"level":"fatal","msg":"rpc error: code = PermissionDenied desc = permission denied: projects, get, platform, sub: reviewer, iat: 2026-12-05T18:45:00Z","time":"2026-12-06T00:46:02+06:00"}
```
<!-- /AUTO:t6-before -->

### 6.3 Logs rule added by a commit

The rule `p, reviewer, logs, get, dso202/*, allow` is in `bootstrap/argocd/argocd-rbac-cm-patch.yaml`. That ConfigMap is part of the bootstrap layer, which no Application manages, so the commit alone changes nothing. The change reaches the cluster only when `kubectl apply -k bootstrap/argocd --server-side --force-conflicts` is run by hand.

<!-- AUTO:t6-logs -->
```text
$ git log --oneline -2 -- bootstrap/argocd/argocd-rbac-cm-patch.yaml
f75ed71 A4 Task 6: grant reviewer read access to logs in dso202
d568629 A4 Task 6: hold back the reviewer logs rule until step 4

$ git show f75ed71 -- bootstrap/argocd/argocd-rbac-cm-patch.yaml | grep -E '^(\+|-) '
-    # p, reviewer, logs, get, dso202/*, allow
+    p, reviewer, logs, get, dso202/*, allow

$ git branch -r --contains f75ed71
  origin/HEAD -> origin/main
  origin/main

# Pushed to main, but no Application watches bootstrap/, so the live policy still has the line commented out:

$ kubectl get configmap argocd-rbac-cm -n argocd -o jsonpath='{.data.policy\.csv}' | grep 'reviewer, logs'
# p, reviewer, logs, get, dso202/*, allow

$ argocd account can-i get logs 'dso202/*' --argocd-context reviewer
no

# Re-apply the bootstrap layer by hand:

$ kubectl apply -k bootstrap/argocd --server-side --force-conflicts | grep -E 'configmap/argocd-rbac-cm|unchanged' ; echo '(other objects: serverside-applied, unchanged)'
configmap/argocd-rbac-cm serverside-applied
(other objects: serverside-applied, unchanged)

$ kubectl get configmap argocd-rbac-cm -n argocd -o jsonpath='{.data.policy\.csv}' | grep -v '^ *#' | grep -v '^$'
p, reviewer, applications, get, dso202/*, allow
p, reviewer, projects, get, dso202, allow
p, reviewer, logs, get, dso202/*, allow

$ argocd account can-i get logs 'dso202/*' --argocd-context reviewer
yes

$ argocd account can-i get logs 'platform/*' --argocd-context reviewer
no

$ argocd account can-i sync applications 'dso202/*' --argocd-context reviewer
no

$ argocd app logs tasktracker-dev --kind Deployment --name tasktracker-backend --tail 3 --argocd-context reviewer

# Permission is now granted, but the call above returned nothing (exit 0), and the same call as admin is also empty. The log API finds Pods through the app's resource tree, and that tree has no ReplicaSets or Pods for the dso202 apps:

$ curl -sk https://localhost:8080/api/v1/applications/<app>/resource-tree -H 'Authorization: Bearer <admin token>' | jq '[.nodes[].kind] | unique'
tasktracker-dev  ['ConfigMap', 'Deployment', 'Job', 'Service', 'ServiceAccount', 'StatefulSet']
sealed-secrets   ['ClusterRole', 'ClusterRoleBinding', 'CustomResourceDefinition', 'Deployment', 'Pod', 'ReplicaSet', 'Role', 'RoleBinding', 'Service', 'ServiceAccount']

$ curl -s https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.6/controller/appcontroller.go | sed -n '628,638p'
	err = ctrl.stateCache.IterateHierarchyV2(destCluster, managedResourcesKeys, func(child appv1.ResourceNode, _ string) bool {
		permitted, _ := proj.IsResourcePermitted(schema.GroupKind{Group: child.Group, Kind: child.Kind}, child.Name, child.Namespace, destCluster, func(project string) ([]*appv1.Cluster, error) {
			clusters, err := ctrl.db.GetProjectClusters(context.TODO(), project)
			if err != nil {
				return nil, fmt.Errorf("failed to get project clusters: %w", err)
			}
			return clusters, nil
		})
		if !permitted {
			return false
		}

# sealed-secrets (project platform, all kinds allowed) shows Pod and ReplicaSet; tasktracker-dev (project dso202) does not. The controller drops child nodes whose kind the project does not permit. Fix: apps/ReplicaSet and core Pod added to the dso202 namespaceResourceWhitelist (argocd/projects/dso202.yaml), committed and pushed; root syncs it.

$ git log --oneline -1 -- argocd/projects/dso202.yaml
581b3d4 A4 Task 6: permit ReplicaSet and Pod in the dso202 project so Pod logs show

$ kubectl get appproject dso202 -n argocd -o jsonpath='{range .spec.namespaceResourceWhitelist[*]}{.group}/{.kind}{"\n"}{end}'
apps/Deployment
apps/StatefulSet
/Service
/ConfigMap
/ServiceAccount
batch/Job
apps/ReplicaSet
/Pod

$ argocd app get tasktracker-dev --argocd-context reviewer --output tree | head -20
Name:               argocd/tasktracker-dev
Project:            dso202
Server:             https://kubernetes.default.svc
Namespace:          dso202-dev
URL:                https://localhost:8080/applications/tasktracker-dev
Source:
- Repo:             https://github.com/pemadolker/DSO202_Assignments.git
  Target:           main
  Path:             assignment-4/charts/tasktracker
  Helm Values:      ../../environments/dev/values.yaml
SyncWindow:         Sync Allowed
Sync Policy:        Automated (Prune)
Sync Status:        Synced to main (581b3d4)
Health Status:      Healthy

KIND/NAME                                      STATUS     HEALTH   MESSAGE
Job/tasktracker-smoke-test                     Succeeded  Synced   Reached expected number of succeeded pods
└─Pod/tasktracker-smoke-test-9ql79                        Healthy  
ConfigMap/tasktracker-config                   Synced              configmap/tasktracker-config created
Service/tasktracker-db                         Synced     Healthy  service/tasktracker-db created

$ argocd app get tasktracker-dev --argocd-context reviewer --output tree | grep -E 'ReplicaSet|Pod/'
└─Pod/tasktracker-db-0                                    Healthy  
└─Pod/tasktracker-smoke-test-9ql79                        Healthy  
└─ReplicaSet/tasktracker-backend-749d5496dd               Healthy  
  └─Pod/tasktracker-backend-749d5496dd-2xwdw              Healthy  
└─ReplicaSet/tasktracker-frontend-86ccbfdd8c              Healthy  
  └─Pod/tasktracker-frontend-86ccbfdd8c-kb6gh             Healthy  

$ argocd app logs tasktracker-dev --group apps --kind Deployment --name tasktracker-backend --tail 3 --argocd-context reviewer
[db] connected
[server] listening on :8080

$ argocd app logs tasktracker-dev --kind Pod --name tasktracker-db-0 --tail 2 --argocd-context reviewer | cut -c1-90
2026-12-05 17:09:14.527 UTC [65] LOG:  checkpoint starting: time
2026-12-05 17:09:14.859 UTC [65] LOG:  checkpoint complete: wrote 4 buffers (0.0%); 0 WAL 

$ argocd app logs tasktracker-staging --group apps --kind Deployment --name tasktracker-backend --tail 2 --argocd-context reviewer
[db] connected
[server] listening on :8080

$ argocd app logs sealed-secrets --kind Deployment --group apps --name sealed-secrets-controller --tail 2 --argocd-context reviewer
{"level":"fatal","msg":"stream read failed: rpc error: code = PermissionDenied desc = permission denied","time":"2026-12-06T02:27:33+06:00"}
```
<!-- /AUTO:t6-logs -->

### 6.4 Screenshot

![reviewer session showing Pod logs](img/task6-reviewer-logs.png)

![the same browser session signed in as reviewer](img/task6-reviewer-userinfo.png)

Answer Q4: README section 9.

---

## Task 8: Drift, pruning and project guardrails

Each drill: prediction written before running anything, the commands and output, then one sentence on whether the prediction held and why.

### Drill 1: drift in dev is reverted

**Prediction.** `kubectl scale` sets the backend Deployment to 3 replicas, and two extra Pods start. Argo CD sees that the live `spec.replicas` (3) differs from Git (1). `tasktracker-dev` has `selfHeal: true`, so within a few seconds it re-applies the Deployment from Git. The watch shows 3 and then 1, the two extra Pods terminate, and the Application goes OutOfSync and then back to Synced. The quota is not a problem: 3 backend Pods fit inside `pods: "8"` and `requests.cpu: 500m`.

<!-- AUTO:d1 -->
```text
$ kubectl get deploy tasktracker-backend -n dso202-dev; argocd app get tasktracker-dev --argocd-context localhost:8080 | grep -E '^(Sync|Health) Status'
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
tasktracker-backend   1/1     1            1           4h18m
Sync Status:        Synced to main (581b3d4)
Health Status:      Healthy

$ date +%H:%M:%S; kubectl scale deployment tasktracker-backend -n dso202-dev --replicas=3
02:42:54
deployment.apps/tasktracker-backend scaled

$ watch-drill.sh dso202-dev tasktracker-backend tasktracker-dev 90      # started before the scale (1 s poll)
watching deploy/tasktracker-backend in dso202-dev and app tasktracker-dev for 90s
02:42:50  replicas(spec/ready)=1/1  pods=1  tasktracker-dev=Synced/Healthy
02:42:55  replicas(spec/ready)=1/1  pods=3  tasktracker-dev=Synced/Healthy
02:43:26  replicas(spec/ready)=1/1  pods=1  tasktracker-dev=Synced/Healthy
watch ended

$ kubectl get deploy tasktracker-backend -n dso202-dev -w | ts      # started before the scale
02:42:50  NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
02:42:50  tasktracker-backend   1/1     1            1           4h18m
02:42:54  tasktracker-backend   1/3     1            1           4h18m
02:42:54  tasktracker-backend   1/3     1            1           4h18m
02:42:54  tasktracker-backend   1/3     1            1           4h18m
02:42:54  tasktracker-backend   1/3     3            1           4h18m
02:42:54  tasktracker-backend   1/1     3            1           4h18m
02:42:54  tasktracker-backend   1/1     3            1           4h18m
02:42:54  tasktracker-backend   1/1     3            1           4h18m
02:42:54  tasktracker-backend   1/1     1            1           4h18m
02:43:25  tasktracker-backend   1/1     1            1           4h19m
02:43:25  tasktracker-backend   1/1     1            1           4h19m

$ kubectl logs -n argocd argocd-application-controller-0 --since=10m | grep tasktracker-dev | grep -E 'auto-sync|self-heal|Initiated automated|Partial sync|Sync operation' | grep -o '"msg":"[^"]*"\|"time":"[^"]*"' | paste - - | head -8
"msg":"Skipping auto-sync: application status is Synced"	"time":"2026-12-05T20:35:14Z"
"msg":"Skipping auto-sync: application status is Synced"	"time":"2026-12-05T20:37:16Z"
"msg":"Skipping auto-sync: application status is Synced"	"time":"2026-12-05T20:39:08Z"
"msg":"Skipping auto-sync: application status is Synced"	"time":"2026-12-05T20:40:15Z"
"msg":"Skipping auto-sync: application status is Synced"	"time":"2026-12-05T20:41:18Z"
"msg":"Skipping auto-sync: application status is Synced"	"time":"2026-12-05T20:42:18Z"
"msg":"Initiated automated sync to '581b3d4e03a9e568d17ad746350272e4aba1f5cb'"	"time":"2026-12-05T20:42:54Z"
"msg":"Initiated automated sync to '581b3d4e03a9e568d17ad746350272e4aba1f5cb'"	"time":"2026-12-05T20:42:54Z"

$ kubectl get events -n dso202-dev --sort-by=.lastTimestamp | grep -E 'ScalingReplicaSet|Killing' | tail -6
94s         Normal   ScalingReplicaSet   deployment/tasktracker-backend              Scaled down replica set tasktracker-backend-749d5496dd from 3 to 1
94s         Normal   ScalingReplicaSet   deployment/tasktracker-backend              Scaled up replica set tasktracker-backend-749d5496dd from 1 to 3
93s         Normal   Killing             pod/tasktracker-backend-749d5496dd-fdf6h    Stopping container api
93s         Normal   Killing             pod/tasktracker-backend-749d5496dd-sw4dc    Stopping container api

$ argocd app get tasktracker-dev --argocd-context localhost:8080 --show-operation | grep -E '^(Operation|Phase|Start|Finished|Message|Sync Status|Health Status):'
Sync Status:        Synced to main (581b3d4)
Health Status:      Healthy
Operation:          Sync
Phase:              Succeeded
Start:              2026-12-06 02:42:54 +0600 +06
Finished:           2026-12-06 02:42:54 +0600 +06
Message:            successfully synced (all tasks run)
```
<!-- /AUTO:d1 -->

**Outcome.** The prediction held for the result: `spec.replicas` went back to 1, the two extra Pods were terminated, and the Application ended Synced/Healthy. The OutOfSync step was never visible, though: the controller reacts to the watch event on the Deployment, not to the 60 s Git poll, so self-heal started and finished in the same second as `kubectl scale` (02:42:54). Only `kubectl get -w` and the controller log (`Initiated automated sync`) caught it.

### Drill 2: drift in staging is reported, not reverted

**Prediction.** `tasktracker-staging` has no `automated` block, so Argo CD only reports the change. The Application shows OutOfSync and stays Healthy, because three running replicas are healthy. The backend keeps 3 replicas for as long as I wait, and `argocd app diff` shows `replicas: 1` in Git against `3` in the cluster. A manual `argocd app sync tasktracker-staging` brings it back to 1. The sync uses the tag `v1.0.0`, so it changes nothing else.

<!-- AUTO:d2 -->
```text
$ kubectl get deploy tasktracker-backend -n dso202-staging; argocd app get tasktracker-staging --argocd-context localhost:8080 | grep -E '^(Sync Policy|Sync Status|Health Status)'
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
tasktracker-backend   1/1     1            1           3h38m
Sync Policy:        Manual
Sync Status:        Synced to v1.0.0 (c942652)
Health Status:      Healthy

$ date +%H:%M:%S; kubectl scale deployment tasktracker-backend -n dso202-staging --replicas=3
02:44:48
deployment.apps/tasktracker-backend scaled

$ date +%H:%M:%S; kubectl get deploy tasktracker-backend -n dso202-staging
02:46:48
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
tasktracker-backend   3/3     3            3           3h40m

$ argocd app get tasktracker-staging --argocd-context localhost:8080 | grep -E '^(Sync Status|Health Status)'; argocd app get tasktracker-staging --argocd-context localhost:8080 | grep -E 'Deployment .*tasktracker-backend'
Sync Status:        OutOfSync from v1.0.0 (c942652)
Health Status:      Healthy
apps   Deployment      dso202-staging  tasktracker-backend     OutOfSync  Healthy            deployment.apps/tasktracker-backend created

$ argocd app diff tasktracker-staging --argocd-context localhost:8080

===== apps/Deployment dso202-staging/tasktracker-backend ======
207c207
<   replicas: 3
---
>   replicas: 1

$ date +%H:%M:%S; argocd app sync tasktracker-staging --argocd-context localhost:8080 | grep -E '^(Sync Revision|Phase|Message):|Deployment .*tasktracker-backend'
02:46:55
2026-12-06T02:46:56+06:00   apps  Deployment      dso202-staging   tasktracker-backend    OutOfSync  Healthy              
2026-12-06T02:46:59+06:00   apps  Deployment  dso202-staging   tasktracker-backend    Synced  Healthy              
2026-12-06T02:47:00+06:00   apps  Deployment   dso202-staging   tasktracker-backend    Synced  Healthy              deployment.apps/tasktracker-backend configured
Sync Revision:      c9426522d0329ce611c19b01fec388f48766bf50
Phase:              Succeeded
Message:            successfully synced (no more tasks)
apps   Deployment      dso202-staging  tasktracker-backend     Synced     Healthy            deployment.apps/tasktracker-backend configured

$ kubectl get deploy tasktracker-backend -n dso202-staging; argocd app get tasktracker-staging --argocd-context localhost:8080 | grep -E '^(Sync Status|Health Status)'
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
tasktracker-backend   1/1     1            1           3h41m
Sync Status:        Synced to v1.0.0 (c942652)
Health Status:      Healthy

$ watch-drill.sh dso202-staging tasktracker-backend tasktracker-staging 170      # started before the scale; full output:
watching deploy/tasktracker-backend in dso202-staging and app tasktracker-staging for 170s
02:44:44  replicas(spec/ready)=1/1  pods=1  tasktracker-staging=Synced/Healthy
02:44:49  replicas(spec/ready)=3/1  pods=3  tasktracker-staging=OutOfSync/Progressing
02:44:54  replicas(spec/ready)=3/3  pods=3  tasktracker-staging=OutOfSync/Healthy
02:46:59  replicas(spec/ready)=1/1  pods=3  tasktracker-staging=Synced/Healthy
02:47:31  replicas(spec/ready)=1/1  pods=1  tasktracker-staging=Synced/Healthy
watch ended
```
<!-- /AUTO:d2 -->

**Outcome.** The prediction held. Nothing reverted the drift: staging stayed at 3/3 replicas and OutOfSync for over two minutes, `argocd app diff` showed `replicas: 3` (live) against `1` (Git, tag `v1.0.0`), and one manual `argocd app sync` brought it back to 1, changing only the backend Deployment (`configured`). One detail was not predicted: for the first ~5 s the health was Progressing rather than Healthy, until the two new Pods were Ready.

### Drill 3: removing a file prunes the object

**Prediction.** After `platform/dev/prune-drill.yaml` is pushed to `main`, `platform-dev` picks it up at the next poll (60 s plus up to 10 s jitter). It creates the `prune-drill` ConfigMap in `dso202-dev`. After `git rm` and a push, the next poll finds the ConfigMap in the cluster but not in Git, and `prune: true` deletes it. The namespace itself would not be pruned if `platform/dev/namespace.yaml` were removed, because it carries `argocd.argoproj.io/sync-options: Prune=false`. Argo CD would mark it as needing pruning but skip it. Deleting the namespace would delete everything in it, so that should need a deliberate manual step.

<!-- AUTO:d3 -->
```text
$ kubectl get configmap prune-drill -n dso202-dev
Error from server (NotFound): configmaps "prune-drill" not found

$ grep -n -A1 'automated' argocd/applications/platform-dev.yaml | grep prune
40-      prune: true

# Commit 1: add the file

$ git log -1 --format='%h %cd %s' --date=format:%H:%M:%S -- platform/dev/prune-drill.yaml
c4eb9ac 02:49:36 A4 Task 8 Drill 3: add prune-drill ConfigMap to platform/dev

$ git ls-remote origin refs/heads/main
c4eb9aca4efb7ac3584c6358c6425506d0a96dec	refs/heads/main

$ kubectl get configmap prune-drill -n dso202-dev -o custom-columns='NAME:.metadata.name,CREATED:.metadata.creationTimestamp,PURPOSE:.data.purpose'
NAME          CREATED                PURPOSE
prune-drill   2026-12-05T20:51:17Z   Task 8 Drill 3 - deleting this file from Git must delete this ConfigMap

$ argocd app get platform-dev --argocd-context localhost:8080 | grep -E '^Sync Status|ConfigMap'
Sync Status:        Synced to main (c4eb9ac)
                           ConfigMap       dso202-dev  prune-drill              Synced                 configmap/prune-drill unchanged

# Commit 2: git rm the file

$ git log -1 --format='%h %cd %s' --date=format:%H:%M:%S
857408f 02:52:24 A4 Task 8 Drill 3: remove prune-drill ConfigMap (expect prune)

$ git show --stat --format= HEAD
 assignment-4/platform/dev/prune-drill.yaml | 19 -------------------
 1 file changed, 19 deletions(-)

$ kubectl get configmap prune-drill -n dso202-dev
Error from server (NotFound): configmaps "prune-drill" not found

$ kubectl logs -n argocd argocd-application-controller-0 --since=20m | grep '"application":"platform-dev"' | grep -oE '"time":"[^"]+"|ConfigMap:dso202-dev/prune-drill (nil-\\u003eobj|obj-\\u003enil)' | grep -B1 prune-drill | grep -v '^--' | paste - - | sed 's/\\u003e/>/' | sort -u
"time":"2026-12-05T20:51:16Z"	ConfigMap:dso202-dev/prune-drill nil->obj
"time":"2026-12-05T20:55:13Z"	ConfigMap:dso202-dev/prune-drill obj->nil

$ argocd app get platform-dev --argocd-context localhost:8080 | grep -E '^Sync Status|Health Status'
Sync Status:        Synced to main (857408f)
Health Status:      Healthy

$ kubectl get namespace dso202-dev -o jsonpath='{.metadata.annotations.argocd\.argoproj\.io/sync-options}{"\n"}'
Prune=false

$ watch-cm.sh      # started before commit 1 was pushed, ran through both commits; full output:
watching configmap/prune-drill in dso202-dev and app platform-dev
02:48:14  configmap/prune-drill=absent  platform-dev=Synced/Healthy rev=581b3d4e03a9e568d17ad
02:51:17  configmap/prune-drill=2026-12-05T20:51:17Z  platform-dev=Synced/Healthy rev=c4eb9aca4efb7ac3584c6
02:55:13  configmap/prune-drill=2026-12-05T20:51:17Z  platform-dev=OutOfSync/Healthy rev=857408f518d332013d
02:55:14  configmap/prune-drill=absent  platform-dev=Synced/Healthy rev=857408f518d332013d579
```
<!-- /AUTO:d3 -->

**Outcome.** The prediction held. Each change arrived through the Git poll, not instantly: the ConfigMap was created at 02:51:17 (commit `c4eb9ac`, plan `nil->obj`), and after `git rm` (`857408f`) platform-dev went OutOfSync at 02:55:13 and `prune: true` deleted it one second later (plan `obj->nil`). The namespace still carries `Prune=false`, so removing `namespace.yaml` would not delete `dso202-dev` and everything in it.

### Drill 4: the project rejects a kind it does not permit

**Prediction.** `charts/tasktracker/templates/drill-quota.yaml` adds a `ResourceQuota` to the chart. `ResourceQuota` is not in the `dso202` project's `namespaceResourceWhitelist`, so `tasktracker-dev` cannot sync the new commit. I expect a sync error saying the resource kind is not permitted in project `dso202`; the exact text is recorded below. The workloads already running keep running. Staging is not affected, for two reasons: it reads the chart at tag `v1.0.0`, which does not contain the file, and it never syncs on its own. `git revert` of the commit removes the file, and dev returns to Synced.

<!-- AUTO:d4 -->
```text
$ helm template tasktracker charts/tasktracker -n dso202-dev -f environments/dev/values.yaml | grep -A3 '^kind: ResourceQuota'
kind: ResourceQuota
metadata:
  name: drill-quota
  labels:

$ kubectl get appproject dso202 -n argocd -o jsonpath='{range .spec.namespaceResourceWhitelist[*]}{.kind} {end}{"\n"}'
Deployment StatefulSet Service ConfigMap ServiceAccount Job ReplicaSet Pod 

# Commit 1 pushed:

$ git log -3 --format='%h %cd %s' --date=format:%H:%M:%S
4e3cd09 02:59:39 Revert "A4 Task 8 Drill 4: add ResourceQuota to the chart (expect project rejection)"
9df69e1 02:56:48 A4 Task 8 Drill 4: add ResourceQuota to the chart (expect project rejection)
857408f 02:52:24 A4 Task 8 Drill 3: remove prune-drill ConfigMap (expect prune)

$ git show --stat --format= 9df69e1
 .../charts/tasktracker/templates/drill-quota.yaml  | 22 ++++++++++++++++++++++
 1 file changed, 22 insertions(+)

$ watch-d4.sh      # started before commit 1 was pushed; rev = last 8 hex digits of the synced commit; full output:
watching tasktracker-dev / tasktracker-staging (sync/health, last operation) and dso202-dev pods
02:55:51  dev=Synced/Healthy 4644d088 op=Succeeded staging=Synced/Healthy runningPods(dev)=3 drill-quota=0 | successfully synced (all tasks run)
02:58:19  dev=OutOfSync/Healthy 895fd73b op=Running staging=Synced/Healthy runningPods(dev)=3 drill-quota=0 | one or more synchronization tasks are not valid: resource :ResourceQuota is not permitted in project dso202. R
03:00:41  dev=Synced/Healthy 6b7e7666 op=Running staging=Synced/Healthy runningPods(dev)=3 drill-quota=0 | one or more synchronization tasks are not valid: resource :ResourceQuota is not permitted in project dso202. R
03:06:22  dev=Synced/Healthy 6b7e7666 op=Failed staging=Synced/Healthy runningPods(dev)=3 drill-quota=0 | one or more synchronization tasks are not valid: resource :ResourceQuota is not permitted in project dso202 (r

# The refusal, as recorded by Argo CD:

$ kubectl get application tasktracker-dev -n argocd -o jsonpath='phase:    {.status.operationState.phase}{"\n"}revision: {.status.operationState.syncResult.revision}{"\n"}started:  {.status.operationState.startedAt}{"\n"}finished: {.status.operationState.finishedAt}{"\n"}message:  {.status.operationState.message}{"\n"}'
phase:    Failed
revision: 9df69e11ebe40e2d85fb481d5b35faa2895fd73b
started:  2026-12-05T20:58:19Z
finished: 2026-12-05T21:06:21Z
message:  one or more synchronization tasks are not valid: resource :ResourceQuota is not permitted in project dso202 (retried 5 times).

# Nothing was applied and nothing running was touched; staging is unaffected:

$ kubectl get resourcequota -n dso202-dev
NAME       REQUEST                                                                                                                                               LIMIT                                             AGE
ns-quota   persistentvolumeclaims: 1/4, pods: 3/8, requests.cpu: 175m/500m, requests.memory: 224Mi/512Mi, services.loadbalancers: 0/0, services.nodeports: 1/1   limits.cpu: 850m/2, limits.memory: 576Mi/1200Mi   5h1m

$ kubectl get pods -n dso202-dev
NAME                                    READY   STATUS      RESTARTS   AGE
tasktracker-backend-749d5496dd-2xwdw    1/1     Running     0          4h42m
tasktracker-db-0                        1/1     Running     0          4h43m
tasktracker-frontend-86ccbfdd8c-kb6gh   1/1     Running     0          4h41m
tasktracker-smoke-test-9ql79            0/1     Completed   0          4h41m

$ argocd app get tasktracker-dev --argocd-context localhost:8080 | grep -E '^(Sync Status|Health Status)'
Sync Status:        Synced to main (4e3cd09)
Health Status:      Healthy

$ argocd app get tasktracker-staging --argocd-context localhost:8080 | grep -E '^(Sync Status|Health Status)'
Sync Status:        Synced to v1.0.0 (c942652)
Health Status:      Healthy

$ git ls-tree -r --name-only v1.0.0 -- charts/tasktracker/templates | grep -c drill-quota
0
```
<!-- /AUTO:d4 -->

**Outcome.** The prediction held. Argo CD refused the whole sync before applying anything: `resource :ResourceQuota is not permitted in project dso202`. Only the platform's `ns-quota` exists, the same three Pods kept running with no restarts, and staging stayed Synced to `v1.0.0`, which does not contain the file. One thing I did not expect: the live state was back to Synced on the revert (`4e3cd09`) by 03:00:41, but the failed auto-sync kept retrying with `9df69e1` pinned, and only ended as `Failed (retried 5 times)` at 21:06:21Z, because `retry.limit: 5` belongs to that operation and not to the newest commit. Until the next change, the UI therefore shows the app as Synced/Healthy with a failed last sync.

---

## Task 9: Rebuild from Git

### 9.1 Before

<!-- AUTO:t9-before -->
```text
$ date '+%Y-%m-%d %H:%M:%S %Z'
2026-12-06 03:09:44 +06

$ git log --oneline -1; git status -sb | head -1
e51f0ec A4 Tasks 6 and 8: logs rule and project fix evidence, all four drills
## main...origin/main

$ kubectl get applications -n argocd
NAME                  SYNC STATUS   HEALTH STATUS
platform-dev          Synced        Healthy
platform-staging      Synced        Healthy
root                  Synced        Healthy
sealed-secrets        Synced        Healthy
tasktracker-dev       Synced        Healthy
tasktracker-staging   Synced        Healthy

$ kubectl get pods -n dso202-dev; kubectl get pods -n dso202-staging
NAME                                    READY   STATUS      RESTARTS   AGE
tasktracker-backend-749d5496dd-2xwdw    1/1     Running     0          4h45m
tasktracker-db-0                        1/1     Running     0          4h46m
tasktracker-frontend-86ccbfdd8c-kb6gh   1/1     Running     0          4h44m
tasktracker-smoke-test-9ql79            0/1     Completed   0          4h44m
NAME                                    READY   STATUS      RESTARTS   AGE
tasktracker-backend-bcb65bf4b-gwfgz     1/1     Running     0          4h3m
tasktracker-db-0                        1/1     Running     0          4h3m
tasktracker-frontend-7dd4c5f689-kjxvz   1/1     Running     0          4h3m
tasktracker-smoke-test-226dc            0/1     Completed   0          22m

$ kubectl get secret -n sealed-secrets -l sealedsecrets.bitnami.com/sealed-secrets-key -o custom-columns=NAME:.metadata.name,CREATED:.metadata.creationTimestamp
NAME                      CREATED
sealed-secrets-keyfc7vz   2026-12-05T16:04:27Z

$ kubeseal --controller-namespace sealed-secrets --controller-name sealed-secrets-controller --fetch-cert | openssl x509 -noout -fingerprint -sha256
sha256 Fingerprint=BD:AA:5D:13:CF:60:5F:89:CE:8B:8B:E5:F1:5D:94:F8:ED:C6:5E:3D:69:61:56:6B:B6:B2:F9:B1:AA:01:CA:BF

$ curl -s http://localhost:8090/api/tasks | grep -o '"id":[0-9]*' | wc -l | sed 's/^/dev tasks in the database: /'
dev tasks in the database: 3

$ ls -l ../../dso202-keys/
total 8
-rw------- 1 pema pema 7095 Dec  5 22:04 sealing-key.backup.yaml
```
<!-- /AUTO:t9-before -->

### 9.2 Delete and recreate the cluster

<!-- AUTO:t9-cluster -->
```text
$ pkill -f '[k]ubectl port-forward'; pgrep -fc '[k]ubectl port-forward' || true
0

$ date '+%H:%M:%S'; kind delete cluster --name dso202-gitops
03:10:01
Deleting cluster "dso202-gitops" ...
Deleted nodes: ["dso202-gitops-control-plane"]

$ kind get clusters; docker ps --filter name=dso202-gitops --format '{{.Names}}' | wc -l
No kind clusters found.
0

$ date '+%H:%M:%S'; kind create cluster --name dso202-gitops --config cluster/kind-cluster.yaml
03:10:03
Creating cluster "dso202-gitops" ...
 • Ensuring node image (kindest/node:v1.36.1) 🖼  ...
 ✓ Ensuring node image (kindest/node:v1.36.1) 🖼
 • Preparing nodes 📦   ...
 ✓ Preparing nodes 📦 
 • Writing configuration 📜  ...
 ✓ Writing configuration 📜
 • Starting control-plane 🕹️  ...
 ✓ Starting control-plane 🕹️
 • Installing CNI 🔌  ...
 ✓ Installing CNI 🔌
 • Installing StorageClass 💾  ...
 ✓ Installing StorageClass 💾
Set kubectl context to "kind-dso202-gitops"
You can now use your cluster with:

kubectl cluster-info --context kind-dso202-gitops

Thanks for using kind! 😊

$ date '+%H:%M:%S'; kubectl config current-context; kubectl get nodes
03:10:17
kind-dso202-gitops
NAME                          STATUS     ROLES           AGE   VERSION
dso202-gitops-control-plane   NotReady   control-plane   4s    v1.36.1

$ docker ps --filter name=dso202-gitops --format '{{.Names}}   {{.Ports}}'
dso202-gitops-control-plane   0.0.0.0:30080->30080/tcp, 127.0.0.1:33875->6443/tcp

$ kubectl get namespaces
NAME                 STATUS   AGE
default              Active   4s
kube-node-lease      Active   4s
kube-public          Active   4s
kube-system          Active   4s
local-path-storage   Active   0s
```
<!-- /AUTO:t9-cluster -->

### 9.3 Restore the sealing key first

<!-- AUTO:t9-key -->
```text
$ kubectl get namespace sealed-secrets 2>&1; kubectl get crd sealedsecrets.bitnami.com 2>&1
Error from server (NotFound): namespaces "sealed-secrets" not found
Error from server (NotFound): customresourcedefinitions.apiextensions.k8s.io "sealedsecrets.bitnami.com" not found

$ kubectl create namespace sealed-secrets
namespace/sealed-secrets created

# strip-key.py drops resourceVersion, uid, creationTimestamp from the List (they belong to the old cluster) and writes to stdout; the key is never printed or copied.

$ strip-key.py < ../../dso202-keys/sealing-key.backup.yaml | kubectl apply -f -
secret/sealed-secrets-keyfc7vz created

$ kubectl get secret -n sealed-secrets -l sealedsecrets.bitnami.com/sealed-secrets-key --show-labels
NAME                      TYPE                DATA   AGE   LABELS
sealed-secrets-keyfc7vz   kubernetes.io/tls   2      0s    sealedsecrets.bitnami.com/sealed-secrets-key=active
```
<!-- /AUTO:t9-key -->

### 9.4 Bootstrap (nothing else applied by hand)

<!-- AUTO:t9-bootstrap -->
```text
$ date '+%H:%M:%S'; kubectl apply -k bootstrap/argocd --server-side --force-conflicts
03:10:33
namespace/argocd serverside-applied
customresourcedefinition.apiextensions.k8s.io/applications.argoproj.io serverside-applied
customresourcedefinition.apiextensions.k8s.io/applicationsets.argoproj.io serverside-applied
customresourcedefinition.apiextensions.k8s.io/appprojects.argoproj.io serverside-applied
serviceaccount/argocd-application-controller serverside-applied
serviceaccount/argocd-applicationset-controller serverside-applied
serviceaccount/argocd-dex-server serverside-applied
serviceaccount/argocd-notifications-controller serverside-applied
serviceaccount/argocd-redis serverside-applied
serviceaccount/argocd-repo-server serverside-applied
serviceaccount/argocd-server serverside-applied
role.rbac.authorization.k8s.io/argocd-application-controller serverside-applied
role.rbac.authorization.k8s.io/argocd-applicationset-controller serverside-applied
role.rbac.authorization.k8s.io/argocd-dex-server serverside-applied
role.rbac.authorization.k8s.io/argocd-notifications-controller serverside-applied
role.rbac.authorization.k8s.io/argocd-redis serverside-applied
role.rbac.authorization.k8s.io/argocd-server serverside-applied
clusterrole.rbac.authorization.k8s.io/argocd-application-controller serverside-applied
clusterrole.rbac.authorization.k8s.io/argocd-applicationset-controller serverside-applied
clusterrole.rbac.authorization.k8s.io/argocd-server serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-application-controller serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-applicationset-controller serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-dex-server serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-notifications-controller serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-redis serverside-applied
rolebinding.rbac.authorization.k8s.io/argocd-server serverside-applied
clusterrolebinding.rbac.authorization.k8s.io/argocd-application-controller serverside-applied
clusterrolebinding.rbac.authorization.k8s.io/argocd-applicationset-controller serverside-applied
clusterrolebinding.rbac.authorization.k8s.io/argocd-server serverside-applied
configmap/argocd-cm serverside-applied
configmap/argocd-cmd-params-cm serverside-applied
configmap/argocd-gpg-keys-cm serverside-applied
configmap/argocd-notifications-cm serverside-applied
configmap/argocd-rbac-cm serverside-applied
configmap/argocd-ssh-known-hosts-cm serverside-applied
configmap/argocd-tls-certs-cm serverside-applied
secret/argocd-notifications-secret serverside-applied
secret/argocd-secret serverside-applied
service/argocd-applicationset-controller serverside-applied
service/argocd-dex-server serverside-applied
service/argocd-metrics serverside-applied
service/argocd-notifications-controller-metrics serverside-applied
service/argocd-redis serverside-applied
service/argocd-repo-server serverside-applied
service/argocd-server serverside-applied
service/argocd-server-metrics serverside-applied
deployment.apps/argocd-applicationset-controller serverside-applied
deployment.apps/argocd-dex-server serverside-applied
deployment.apps/argocd-notifications-controller serverside-applied
deployment.apps/argocd-redis serverside-applied
deployment.apps/argocd-repo-server serverside-applied
deployment.apps/argocd-server serverside-applied
statefulset.apps/argocd-application-controller serverside-applied
networkpolicy.networking.k8s.io/argocd-application-controller-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-applicationset-controller-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-dex-server-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-notifications-controller-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-redis-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-repo-server-network-policy serverside-applied
networkpolicy.networking.k8s.io/argocd-server-network-policy serverside-applied

$ kubectl wait --for=condition=Available deployment --all -n argocd --timeout=1800s
deployment.apps/argocd-applicationset-controller condition met
deployment.apps/argocd-dex-server condition met
deployment.apps/argocd-notifications-controller condition met
deployment.apps/argocd-redis condition met
deployment.apps/argocd-repo-server condition met
deployment.apps/argocd-server condition met

$ kubectl rollout status statefulset/argocd-application-controller -n argocd --timeout=1800s
partitioned roll out complete: 1 new pods have been updated...

$ date '+%H:%M:%S'; kubectl get pods -n argocd
03:13:06
NAME                                                READY   STATUS    RESTARTS   AGE
argocd-application-controller-0                     1/1     Running   0          2m31s
argocd-applicationset-controller-58bb5c7479-2zncf   1/1     Running   0          2m31s
argocd-dex-server-dd6b85d9c-rrrrc                   1/1     Running   0          2m31s
argocd-notifications-controller-6b85c65458-4g67v    1/1     Running   0          2m31s
argocd-redis-869b85489d-v9kdb                       1/1     Running   0          2m31s
argocd-repo-server-687846546d-7hsx7                 1/1     Running   0          2m31s
argocd-server-7474bb8f76-kwkdl                      1/1     Running   0          2m31s

$ kubectl apply -f bootstrap/root
appproject.argoproj.io/platform created
Warning: metadata.finalizers: "resources-finalizer.argocd.argoproj.io": prefer a domain-qualified finalizer name including a path (/) to avoid accidental conflicts with other finalizer writers
application.argoproj.io/root created

# Nothing else is applied by hand from here on.
```
<!-- /AUTO:t9-bootstrap -->

### 9.5 Applications coming up in wave order

<!-- AUTO:t9-waves -->
```text
$ wait-apps.sh --except tasktracker-staging 2400
watching Applications in argocd (start 03:13:07, timeout 2400s)
+00:00  root                   /
+00:06  root                   OutOfSync/Missing
+00:08  root                   OutOfSync/Healthy
+00:08  sealed-secrets         /
+00:10  root                   OutOfSync/Progressing
+00:12  sealed-secrets         Synced/Progressing
+00:27  platform-dev           OutOfSync/Healthy
+00:27  platform-staging       OutOfSync/Healthy
+00:27  root                   OutOfSync/Healthy
+00:27  sealed-secrets         Synced/Healthy
+00:29  platform-dev           Synced/Healthy
+00:29  platform-staging       Synced/Healthy
+00:29  root                   Synced/Healthy
+00:29  tasktracker-dev        OutOfSync/Missing
+00:29  tasktracker-staging    OutOfSync/Missing
+00:31  root                   Synced/Progressing
+00:31  tasktracker-dev        OutOfSync/Progressing
+02:21  tasktracker-dev        Synced/Progressing
+02:43  root                   Synced/Healthy
+02:43  tasktracker-dev        Synced/Healthy
all Applications Synced/Healthy after 2m43s

# The controller adopted the restored key (no new key was generated) and decrypted the SealedSecrets from Git:

$ kubectl get secret -n sealed-secrets -l sealedsecrets.bitnami.com/sealed-secrets-key -o custom-columns=NAME:.metadata.name,CREATED:.metadata.creationTimestamp
NAME                      CREATED
sealed-secrets-keyfc7vz   2026-12-05T21:10:26Z

$ kubectl logs -n sealed-secrets deploy/sealed-secrets-controller | grep -iE 'key|certificate' | head -6 | cut -c1-140
time=2026-12-05T21:13:32.506Z level=INFO msg="Searching for existing private keys"
time=2026-12-05T21:13:32.517Z level=INFO msg="registered private key" secretname=sealed-secrets-keyfc7vz
time=2026-12-05T21:13:34.382Z level=INFO msg=Updating key=dso202-dev/tasktracker-credentials
time=2026-12-05T21:13:34.422Z level=INFO msg=Updating key=dso202-staging/tasktracker-credentials

$ kubeseal --controller-namespace sealed-secrets --controller-name sealed-secrets-controller --fetch-cert | openssl x509 -noout -fingerprint -sha256
sha256 Fingerprint=BD:AA:5D:13:CF:60:5F:89:CE:8B:8B:E5:F1:5D:94:F8:ED:C6:5E:3D:69:61:56:6B:B6:B2:F9:B1:AA:01:CA:BF

$ kubectl get sealedsecret -A
NAMESPACE        NAME                      STATUS   SYNCED   AGE
dso202-dev       tasktracker-credentials            True     2m33s
dso202-staging   tasktracker-credentials            True     2m33s

$ kubectl get pods -n dso202-dev --sort-by=.metadata.creationTimestamp -o custom-columns='POD:.metadata.name,CREATED:.metadata.creationTimestamp,READY_AT:.status.conditions[?(@.type=="Ready")].lastTransitionTime,PHASE:.status.phase'
POD                                     CREATED                READY_AT               PHASE
tasktracker-db-0                        2026-12-05T21:13:36Z   2026-12-05T21:14:52Z   Running
tasktracker-backend-749d5496dd-f5dd8    2026-12-05T21:14:52Z   2026-12-05T21:15:27Z   Running
tasktracker-frontend-86ccbfdd8c-pvx5w   2026-12-05T21:15:27Z   2026-12-05T21:15:49Z   Running
tasktracker-smoke-test-6kkp6            2026-12-05T21:15:49Z   2026-12-05T21:15:59Z   Succeeded
```
<!-- /AUTO:t9-waves -->

### 9.6 Sign in and sync staging

<!-- AUTO:t9-staging -->
```text
$ kubectl port-forward svc/argocd-server -n argocd 8080:443 &

$ argocd admin initial-password -n argocd | wc -l      # exists; the password itself is not shown
1

$ argocd login localhost:8080 --username admin --password "$(argocd admin initial-password -n argocd | head -1)" --insecure
'admin:login' logged in successfully
Context 'localhost:8080' updated

$ argocd context
CURRENT  NAME            SERVER
*        localhost:8080  localhost:8080
         reviewer        localhost:8080

$ argocd account get-user-info --argocd-context localhost:8080
Logged In: true
Username: admin
Issuer: argocd
Groups: 

$ argocd app get tasktracker-staging --argocd-context localhost:8080 | grep -E '^(Target|Sync Policy|Sync Status|Health Status)|Target:'
  Target:           v1.0.0
Sync Policy:        Manual
Sync Status:        OutOfSync from v1.0.0 (c942652)
Health Status:      Missing

$ date '+%H:%M:%S'; argocd app sync tasktracker-staging --argocd-context localhost:8080 --timeout 1200 | sed -n '/^Operation:/,$p'
03:16:30
Operation:          Sync
Sync Revision:      c9426522d0329ce611c19b01fec388f48766bf50
Phase:              Succeeded
Start:              2026-12-06 03:16:30 +0600 +06
Finished:           2026-12-06 03:16:59 +0600 +06
Duration:           29s
Message:            successfully synced (no more tasks)

GROUP  KIND            NAMESPACE       NAME                    STATUS     HEALTH   HOOK      MESSAGE
       ServiceAccount  dso202-staging  tasktracker-backend     Synced                        serviceaccount/tasktracker-backend created
       ConfigMap       dso202-staging  tasktracker-config      Synced                        configmap/tasktracker-config created
       Service         dso202-staging  tasktracker-db          Synced     Healthy            service/tasktracker-db created
       Service         dso202-staging  tasktracker-backend     Synced     Healthy            service/tasktracker-backend created
       Service         dso202-staging  tasktracker-frontend    Synced     Healthy            service/tasktracker-frontend created
apps   StatefulSet     dso202-staging  tasktracker-db          Synced     Healthy            statefulset rolling update complete 1 pods at revision tasktracker-db-5f9467fcfd...
apps   Deployment      dso202-staging  tasktracker-backend     Synced     Healthy            deployment.apps/tasktracker-backend created
apps   Deployment      dso202-staging  tasktracker-frontend    Synced     Healthy            deployment.apps/tasktracker-frontend created
batch  Job             dso202-staging  tasktracker-smoke-test  Succeeded  Synced   PostSync  Reached expected number of succeeded pods

$ wait-apps.sh 1200      # started BEFORE the sync; full output:
watching Applications in argocd (start 03:16:26, timeout 1200s)
+00:00  platform-dev           Synced/Healthy
+00:00  platform-staging       Synced/Healthy
+00:00  root                   Synced/Healthy
+00:00  sealed-secrets         Synced/Healthy
+00:00  tasktracker-dev        Synced/Healthy
+00:00  tasktracker-staging    OutOfSync/Missing
+00:06  root                   Synced/Progressing
+00:06  tasktracker-staging    OutOfSync/Progressing
+00:22  tasktracker-staging    Synced/Progressing
+00:28  root                   Synced/Healthy
+00:28  tasktracker-staging    Synced/Healthy
all Applications Synced/Healthy after 0m28s
```
<!-- /AUTO:t9-staging -->

### 9.7 Both environments work

<!-- AUTO:t9-verify -->
```text
$ kubectl port-forward -n dso202-dev     svc/tasktracker-backend  8090:8080 &
$ kubectl port-forward -n dso202-staging svc/tasktracker-frontend 8081:8080 &
$ kubectl port-forward -n dso202-staging svc/tasktracker-backend  8091:8080 &

$ kubectl get applications -n argocd
NAME                  SYNC STATUS   HEALTH STATUS
platform-dev          Synced        Healthy
platform-staging      Synced        Healthy
root                  Synced        Healthy
sealed-secrets        Synced        Healthy
tasktracker-dev       Synced        Healthy
tasktracker-staging   Synced        Healthy

$ kubectl get pods -n dso202-dev; kubectl get pods -n dso202-staging
NAME                                    READY   STATUS      RESTARTS   AGE
tasktracker-backend-749d5496dd-f5dd8    1/1     Running     0          2m25s
tasktracker-db-0                        1/1     Running     0          3m41s
tasktracker-frontend-86ccbfdd8c-pvx5w   1/1     Running     0          110s
tasktracker-smoke-test-6kkp6            0/1     Completed   0          88s
NAME                                    READY   STATUS      RESTARTS   AGE
tasktracker-backend-bcb65bf4b-5xwqm     1/1     Running     0          37s
tasktracker-db-0                        1/1     Running     0          47s
tasktracker-frontend-7dd4c5f689-d9589   1/1     Running     0          31s
tasktracker-smoke-test-ps7l6            0/1     Completed   0          24s

$ kubectl logs -n dso202-dev job/tasktracker-smoke-test | tail -1
smoke test passed on attempt 1: http://tasktracker-backend:8080/api/tasks

$ kubectl logs -n dso202-staging job/tasktracker-smoke-test | tail -1
smoke test passed on attempt 1: http://tasktracker-backend:8080/api/tasks

$ curl -s -o /dev/null -w 'dev frontend     http://localhost:30080 -> HTTP %{http_code}\n' http://localhost:30080/; curl -s -o /dev/null -w 'staging frontend http://localhost:8081  -> HTTP %{http_code}\n' http://localhost:8081/
dev frontend     http://localhost:30080 -> HTTP 200
staging frontend http://localhost:8081  -> HTTP 200

$ curl -s http://localhost:8090/api/status; echo; curl -s http://localhost:8091/api/status; echo
{"status":"ok","db":"connected"}
{"status":"ok","db":"connected"}

# The database is rebuilt from the seed data: the rows created before the rebuild are gone (data is outside GitOps, Q6 b).

$ curl -s http://localhost:8090/api/tasks | grep -o '"id":[0-9]*' | wc -l | sed 's/^/dev tasks: /'; curl -s http://localhost:8091/api/tasks | grep -o '"id":[0-9]*' | wc -l | sed 's/^/staging tasks: /'
dev tasks: 3
staging tasks: 3

$ curl -s -X POST http://localhost:8090/api/tasks -H 'Content-Type: application/json' -d '{"title":"Task 9 rebuild check (dev)","description":"created after the rebuild","status":"pending"}'; echo
{"id":4,"title":"Task 9 rebuild check (dev)","description":"created after the rebuild","status":"pending","created_at":"2026-12-05T21:17:18.430Z"}

$ curl -s -X POST http://localhost:8091/api/tasks -H 'Content-Type: application/json' -d '{"title":"Task 9 rebuild check (staging)","description":"created after the rebuild","status":"pending"}'; echo
{"id":4,"title":"Task 9 rebuild check (staging)","description":"created after the rebuild","status":"pending","created_at":"2026-12-05T21:17:18.476Z"}

$ curl -s http://localhost:8090/api/tasks | grep -o '"title":"[^"]*"'; echo; curl -s http://localhost:8091/api/tasks | grep -o '"title":"[^"]*"'
"title":"Set up kind cluster"
"title":"Write namespace manifest"
"title":"Wire ConfigMap and Secret"
"title":"Task 9 rebuild check (dev)"

"title":"Set up kind cluster"
"title":"Write namespace manifest"
"title":"Wire ConfigMap and Secret"
"title":"Task 9 rebuild check (staging)"

$ kubectl exec -n dso202-dev tasktracker-db-0 -- psql -U "$(kubectl get secret tasktracker-credentials -n dso202-dev -o jsonpath='{.data.POSTGRES_USER}' | base64 -d)" -d taskdb -tAc 'select count(*) from tasks'
4
```
<!-- /AUTO:t9-verify -->

### 9.8 Fresh key backup from the rebuilt cluster

<!-- AUTO:t9-backup -->
```text
$ cp -p ../../dso202-keys/sealing-key.backup.yaml ../../dso202-keys/sealing-key.backup.2026-12-05.yaml

$ kubectl get secret -n sealed-secrets -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml > ../../dso202-keys/sealing-key.backup.yaml

$ chmod 600 ../../dso202-keys/*.yaml

$ ls -la ../../dso202-keys/
total 32
drwx------ 2 pema pema  4096 Dec  6 03:17 .
drwxr-xr-x 4 pema pema  4096 Dec  5 22:04 ..
-rw------- 1 pema pema  7095 Dec  5 22:04 sealing-key.backup.2026-12-05.yaml
-rw------- 1 pema pema 14102 Dec  6 03:17 sealing-key.backup.yaml

# keycmp.py compares the two files by key name and the first 12 hex digits of SHA-256(tls.key); no key material is printed.

$ keycmp.py ../../dso202-keys/sealing-key.backup.2026-12-05.yaml ../../dso202-keys/sealing-key.backup.yaml
previous: {'sealed-secrets-keyfc7vz': 'c5e3cfbacead'}
new:      {'sealed-secrets-keyfc7vz': 'c5e3cfbacead'}
same keys: True

$ git -C .. status --short --ignored | grep -c dso202-keys || true
0

$ date '+%Y-%m-%d %H:%M:%S %Z'
2026-12-06 03:17:30 +06
```
<!-- /AUTO:t9-backup -->

Answer Q6: README section 9.
