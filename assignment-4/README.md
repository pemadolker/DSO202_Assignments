<!--
=============================================================================
File        : assignment-4/README.md
Assignment  : DSO202 Assignment 4
Descriptor  : Unit IV 4.1-4.4 - GitOps with Argo CD (sections 11 and 12 of the brief)
Purpose     : What this folder is, the pinned versions, how credentials are
              handled, the full rebuild and cleanup commands, and my answers
              to Q1-Q6. Command output is in docs/evidence.md.
=============================================================================
-->

# DSO202 Assignment 4: GitOps Delivery of the Task Tracker with Argo CD

**Student:** Pema Dolker (02230294)

## Table of Contents

1. [Purpose](#1-purpose)
2. [Repository layout](#2-repository-layout)
3. [Pinned versions](#3-pinned-versions)
4. [Environments, projects and sync waves](#4-environments-projects-and-sync-waves)
5. [How a change reaches each environment](#5-how-a-change-reaches-each-environment)
6. [How credentials are handled](#6-how-credentials-are-handled)
7. [Rebuild from scratch](#7-rebuild-from-scratch)
8. [Cleanup](#8-cleanup)
9. [Answers to Q1-Q6](#9-answers-to-q1-q6)

---

## 1. Purpose

Assignment 3 left me with a Helm chart for the three-tier Task Tracker (nginx frontend, Node.js backend, PostgreSQL), but it was still installed by running `helm install` by hand. In this assignment nobody deploys by hand. Argo CD runs inside a kind cluster, reads the desired state from this repository and keeps the cluster equal to it:

- Argo CD itself is installed from a pinned, versioned Kustomize file (`bootstrap/argocd/`).
- After the bootstrap, every object comes from Git through one root Application (app of apps).
- `dev` follows `main` and heals itself, while `staging` is pinned to a tag and changes only when a person syncs it.
- Database credentials are in Git only as SealedSecrets. Only the controller in the cluster can decrypt them.
- The whole environment can be rebuilt on a new cluster from this folder plus one backed-up key (Task 9).

**Repository.** The brief names the repository `dso202-gitops`. My assignments share one repository, `https://github.com/pemadolker/DSO202_Assignments.git`, and this assignment is the `assignment-4/` folder in it. Every Application therefore uses that URL, spelled the same way everywhere, with paths that start with `assignment-4/`. Section 9, Q6 discusses what this costs.

## 2. Repository layout

One concern per directory (brief, section 7):

```text
assignment-4/
├── bootstrap/                  applied by hand, once per cluster
│   ├── argocd/                 Argo CD v3.5.6 (pinned upstream manifest) + my ConfigMap/Deployment patches
│   └── root/                   'platform' AppProject + 'root' Application
├── argocd/                     watched by 'root': every other AppProject and Application
│   ├── projects/dso202.yaml    workload project (narrow)
│   └── applications/           sealed-secrets, platform-{dev,staging}, tasktracker-{dev,staging}
├── platform/{dev,staging}/     namespace, ResourceQuota + LimitRange, RBAC, SealedSecret
├── charts/tasktracker/         the workload chart (chart contract C1-C11, smoke-test hook)
├── environments/{dev,staging}/ the only differences between the environments (values files)
├── cluster/kind-cluster.yaml   the kind cluster (one node, host port 30080 -> dev frontend)
└── docs/evidence.md            command output for every task, plus docs/img/ screenshots
```

Environments differ only by values file and Git revision. Nothing in `charts/` knows which environment it is rendered for.

## 3. Pinned versions

| Component | Version | Where it is pinned |
|---|---|---|
| Argo CD (server and `argocd` CLI) | v3.5.6 | `bootstrap/argocd/kustomization.yaml` (release-tag URL) |
| Sealed Secrets Helm chart | 2.20.0 (controller 0.40.0) | `argocd/applications/sealed-secrets.yaml` |
| `kubeseal` | v0.40.0 | local tool |
| kind / node image | v0.32.0 / `kindest/node:v1.36.1` | Practical 1; `cluster/kind-cluster.yaml` |
| Helm | v4.3.0 | local tool (as in Assignment 3) |
| Task Tracker images | `pdolker/dso202-{frontend,backend,db}`, tags `1.0` (and `1.1` from Task 7) | `environments/<env>/values.yaml` |
| Smoke-test image | `busybox:1.37` | `charts/tasktracker/values.yaml` |

No file uses `latest`, `stable`, `master` or `HEAD`. `dev` tracks the branch `main`, as the brief requires, and `staging` tracks a tag. The `pdolker/` images are my amd64 rebuilds of the tutor's arm64-only images, with no code changes, as approved in Assignment 1 (see the top-level README).

## 4. Environments, projects and sync waves

| | dev | staging |
|---|---|---|
| Application | `tasktracker-dev` | `tasktracker-staging` |
| Namespace | `dso202-dev` | `dso202-staging` |
| Git revision | `main` | tag (`v1.0.0` at Task 5) |
| Sync | automated, prune + self-heal | manual (`argocd app sync`) |
| Frontend | `http://localhost:30080` (NodePort, mapped by kind) | `kubectl port-forward ... 8081:8080` |
| Backend for the browser | port-forward to `localhost:8090` | port-forward to `localhost:8091` |

**Two AppProjects.**
- `platform` is administrator-level. It is the only project that may target the `argocd` namespace, and it owns the root, the Sealed Secrets controller and the platform objects.
- `dso202` holds only the two workload Applications. It may deploy only to `dso202-dev` and `dso202-staging`, may create no cluster-scoped kinds, and may create only the six namespaced kinds the chart renders (Deployment, StatefulSet, Service, ConfigMap, ServiceAccount and Job) plus ReplicaSet and Pod. The chart never renders those two. They are listed because Argo CD leaves child resources of non-permitted kinds out of an application's resource tree, so without them no Pod is visible and Pod logs cannot be read (found in Task 6).

So the chart can never create its own namespace, quota, Role or Secret. Task 8, Drill 4 shows that rule being enforced.

**Waves.** The root Application creates its children in this order. Each wave waits for the previous one to be Healthy, because of the Application health check restored in `argocd-cm`:

| Wave | Object |
|---|---|
| -3 | `dso202` AppProject |
| -2 | `sealed-secrets` (controller and CRD) |
| -1 | `platform-dev`, `platform-staging` (namespace, quota, RBAC, SealedSecret) |
| 0 | `tasktracker-dev`, `tasktracker-staging` |

Inside the chart, the database StatefulSet is wave 0, the backend wave 1 and the frontend wave 2. After all three are Healthy, a PostSync Job calls `GET /api/tasks` on the backend Service.

## 5. How a change reaches each environment

1. **Release to dev.** A pull request changes `environments/dev/values.yaml` and merges into `main`. Argo CD notices it at the next poll, after at most 60 s plus 10 s jitter, because a laptop cluster cannot receive GitHub webhooks.
2. **Promote to staging.** Tag the tested commit (`v1.x.0`), then open a pull request that changes `targetRevision` in `argocd/applications/tasktracker-staging.yaml`. After the merge, `root` updates the Application and staging shows OutOfSync. A person runs `argocd app sync tasktracker-staging`.
3. **Recover.** Run `git revert` and merge. `argocd app rollback` is refused while automated sync is on, because Git is the only source of truth (Task 7).

The bootstrap layer (`bootstrap/`) is the one exception. Argo CD does not manage it, so a change there, such as the Task 6 RBAC rule, has to be re-applied by hand with `kubectl apply -k bootstrap/argocd --server-side --force-conflicts`.

## 6. How credentials are handled

- **Plaintext exists only on my laptop.** It is in `secrets-plain/<env>.env`, which `.gitignore` covers along with `*-plain.yaml`, `*.key`, `*sealing-key*` and `*.backup.yaml`. The ignore file was the first commit, before any secret existed.
- **Each environment is sealed separately**, with different passwords, using strict scope:
  ```bash
  kubectl create secret generic tasktracker-credentials --namespace dso202-dev \
    --from-env-file=secrets-plain/dev.env --dry-run=client -o yaml \
    | kubeseal --format yaml > platform/dev/tasktracker-credentials.sealed.yaml
  ```
  Only the SealedSecret is committed. The controller in the cluster turns it into the Secret `tasktracker-credentials`. The chart only refers to that Secret by name (`credentials.existingSecret`, contract C3) and never renders a Secret.
- **The sealing key never enters the repository.** It is backed up to `~/dso202-keys/sealing-key.backup.yaml`, outside the repository, with mode `600`. On the laptop used for Tasks 5-9 the folder is `dso202-keys/` next to the repository folder (`../../dso202-keys` from `assignment-4/`), and the previous backup is kept as a dated copy. A fresh backup is taken after each rebuild, because the controller adds a new key every 30 days and the backup must contain all of them.
- **Git history was checked**, both for every credential value and for its base64 form, with `git log --all -S'<value>'`. No commit contains any of them (`docs/evidence.md`, Task 4.5).

## 7. Rebuild from scratch

Run from `assignment-4/` on a machine with the tools in section 3. You need the key backup `~/dso202-keys/sealing-key.backup.yaml`. Without it, see Q2.

```bash
# 1. Cluster (host port 30080 -> dev frontend)
kind create cluster --name dso202-gitops --config cluster/kind-cluster.yaml

# 2. Restore the sealing key BEFORE the controller exists, so it adopts the old
#    key instead of generating a new one. If apply complains about resourceVersion
#    or uid, delete resourceVersion, uid and creationTimestamp from each item.
kubectl create namespace sealed-secrets
kubectl apply -f ~/dso202-keys/sealing-key.backup.yaml

# 3. Bootstrap layer: Argo CD with my patches (server-side: the CRDs are too large
#    for the last-applied annotation)
kubectl apply -k bootstrap/argocd --server-side --force-conflicts
kubectl wait --for=condition=Available deployment --all -n argocd --timeout=300s
kubectl rollout status statefulset/argocd-application-controller -n argocd --timeout=300s

# 4. The platform project and the root Application. Nothing else is applied by hand.
kubectl apply -f bootstrap/root
kubectl get applications -n argocd -w        # wait for every Application to be Healthy

# 5. Sign in and promote staging (its first sync is manual)
kubectl port-forward svc/argocd-server -n argocd 8080:443 &
argocd admin initial-password -n argocd
argocd login localhost:8080 --username admin --insecure
argocd app sync tasktracker-staging

# 6. Use the app
#    dev:     http://localhost:30080   (+ backend for the browser below)
kubectl port-forward -n dso202-dev     svc/tasktracker-backend  8090:8080 &
kubectl port-forward -n dso202-staging svc/tasktracker-frontend 8081:8080 &
kubectl port-forward -n dso202-staging svc/tasktracker-backend  8091:8080 &
#    staging: http://localhost:8081

# 7. Take a fresh key backup from the rebuilt cluster
kubectl get secret -n sealed-secrets -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml \
  > ~/dso202-keys/sealing-key.backup.yaml
chmod 600 ~/dso202-keys/sealing-key.backup.yaml
```

The `reviewer` password (Task 6) is not in Git. After a rebuild, set it again with `argocd account update-password --account reviewer`.

## 8. Cleanup

```bash
pkill -f 'kubectl port-forward'                 # stop the port-forwards started above
kind delete cluster --name dso202-gitops        # deletes Argo CD, both environments and their data
```

Keep `~/dso202-keys/`. Without the key, the SealedSecrets in Git can never be decrypted again. Delete `secrets-plain/` only if the plaintext credentials are stored somewhere else, because re-sealing needs them.

## 9. Answers to Q1-Q6

### Q1 (Task 3): Why is `platform` applied by hand while `dso202` comes from the root, and what is the risk if `dso202` may deploy into `argocd`?

The root Application has to belong to a project, and Argo CD refuses an Application whose project does not exist. So `platform` must exist before `root` can be created, and `root` cannot create the project it depends on. There is a second reason. `platform` can deploy anywhere, including the `argocd` namespace and any cluster-scoped kind. If a file in a watched directory defined `platform`, a single commit could widen the project's own permissions. Applying it by hand keeps the most powerful object outside the path that ordinary commits travel. `dso202` has no such problem: `root` already exists when it is created (wave -3), and it is narrow, so it is safe for it to be managed and reviewed through Git like everything else.

If `dso202` could deploy into `argocd`, anyone who can merge to the chart would effectively be an Argo CD administrator. `ConfigMap` is in the `dso202` whitelist, so a chart template could replace `argocd-rbac-cm` and give any account `role:admin`. If `Application` were also allowed, a template could create an Application in the `platform` project and use that project's unlimited permissions to deploy anything, anywhere in the cluster. The upstream documentation says it directly: a project that can deploy into the Argo CD namespace has administrator rights. That is why only `platform` lists `argocd` as a destination.

### Q2 (Task 4): What does strict scope prevent, what is lost, and what must be done if the sealing key is lost?

**What strict scope prevents.** With strict scope, the Secret's name and namespace are part of the encryption, so the ciphertext decrypts only as `tasktracker-credentials` in the namespace it was sealed for. Someone who can create SealedSecrets in a namespace cannot copy my staging file into a namespace they control, or rename it, and get the controller to decrypt staging's password for them. The controller refuses because the name or namespace does not match.

**What is lost.** Flexibility. The same file cannot be used for dev and staging. A Secret cannot be renamed or moved to another namespace without the plaintext and a new `kubeseal` run. Any rename in the chart (for example `credentials.existingSecret`) also needs a re-seal.

**If the key is lost.** Nothing can decrypt the SealedSecrets in Git any more, and the ciphertext is useless. A new cluster's controller generates a new key. I would then:
1. Recover the credentials from where they are really stored (`secrets-plain/` or a password manager), or create new ones.
2. Re-seal both environments against the new controller (`kubeseal --fetch-cert`), commit, and let `platform-*` sync.
3. Take a new key backup at once.

If the database volume survived and the credentials changed, the password also has to be changed inside PostgreSQL (`ALTER USER ...`), because `POSTGRES_PASSWORD` is only read when the data directory is first initialised. If the old key was not just lost but leaked, rotating the key is not enough. Every value sealed with it must be treated as exposed and changed, because the old ciphertext stays in Git history forever.

### Q3 (Task 5): What is the difference between `Synced` and `Healthy`? Give an example of `Synced` but not `Healthy`.

`Synced` compares two descriptions: the live objects match what Git renders for that revision. `Healthy` looks at the objects' behaviour: the health checks say the resources actually work. For example, a Deployment has its new Pods available, a StatefulSet's replicas are ready, and a child Application is itself Healthy (the Lua check in `argocd-cm`). Argo CD can apply a manifest perfectly (Synced) and the result can still be starting (Progressing) or broken (Degraded).

**Example from my Task 5 output** (`docs/evidence.md`, 5.2):

```text
+00:10  root                   Synced/Healthy
+00:16  root                   Synced/Progressing
+00:16  tasktracker-dev        OutOfSync/Progressing
```

At +00:16, `root` is Synced: every child Application object in the cluster matches the files under `argocd/`. But it is Progressing, because the restored health check passes `tasktracker-dev`'s health upward, and `tasktracker-dev` was still creating its database and backend.

**How to provoke `Synced` + `Degraded` in dev on purpose:** in `environments/dev/values.yaml`, set

```yaml
backend:
  resources: {requests: {cpu: 50m, memory: 16Mi}, limits: {cpu: 250m, memory: 16Mi}}
```

That is allowed by the LimitRange minimum and the quota. Argo CD applies it, so the Application is Synced, but 16 MiB is below what Node.js needs to start, so the container should be OOM-killed in a loop. After `progressDeadlineSeconds: 120` (contract C6) the Deployment reports `ProgressDeadlineExceeded`, and Argo CD shows `Synced / Degraded` until the commit is reverted.

### Q4 (Task 6): Argo CD RBAC compared with Kubernetes RBAC, and what SSO would change

**What each one controls.**
- **Argo CD RBAC** controls what a user of Argo CD may do through the Argo CD API, UI and CLI: `get`, `sync`, `delete` or `override` applications, read `logs`, `exec` into Pods, manage projects, clusters and repositories, each limited to a project or application (`dso202/*`). It knows nothing about kubectl.
- **Kubernetes RBAC (Assignment 2)** controls what an identity authenticated to the Kubernetes API server, a user or a ServiceAccount, may do to API resources (verbs on kinds in a namespace or cluster-wide). It knows nothing about Argo CD users.

**Where each is configured.**
- Argo CD: accounts in `argocd-cm` (`accounts.reviewer: login`), and policy in `argocd-rbac-cm` (`policy.csv`, `policy.default`). Both are in `bootstrap/argocd/`. Projects can also define their own roles.
- Kubernetes: Role/ClusterRole plus RoleBinding/ClusterRoleBinding objects. Mine are in `platform/<env>/rbac.yaml` (`readonly-sa`, `namespace-reader`).

**How they connect.** Argo CD acts on the cluster with its own ServiceAccount (`argocd-application-controller`, bound to a broad ClusterRole). Argo CD RBAC decides what a person may ask Argo CD to do, and Kubernetes RBAC decides what Argo CD's controller (or a kubectl user) may do in the cluster. `reviewer` has no Kubernetes credentials at all. In the other direction, someone with Kubernetes rights can bypass Argo CD completely: the `kubectl scale` drills in Task 8 do exactly that.

**With SSO (written answer only, not configured):** the `reviewer` local account would disappear from `argocd-cm`. Policies would no longer name local accounts. They would name roles, and SSO groups from the identity provider's token would be mapped to those roles:

```text
p, role:reviewer, applications, get, dso202/*, allow
p, role:reviewer, projects,     get, dso202,   allow
p, role:reviewer, logs,         get, dso202/*, allow
g, dso202-reviewers, role:reviewer        # an IdP group, from the 'groups' claim
```

`argocd-rbac-cm` would also set `scopes: '[groups, email]'` so the group claim is read. Access would then be granted or removed in the identity provider, by group membership, without editing this file.

### Q5 (Task 7)

_Task 7 is not done yet; this answer will be written with it._

### Q6 (Task 9): (a) One repository for chart and configuration; (b) what is outside GitOps control

**(a)** The Argo CD documentation recommends keeping application source and configuration manifests in separate repositories. I keep the chart and both environments' values in one folder, and that folder is inside a repository that also holds Assignments 1-3.

Advantages:
1. **One commit and one tag describe a release completely.** `v1.0.0` pins the chart templates and `environments/staging/values.yaml` together. Promoting staging is one `targetRevision` change, and a `git revert` undoes a template change and a values change together.
2. **Simple to run and rebuild.** There is one repository URL, one `sourceRepos` entry, no repository credentials (it is public), and one clone to make on a new machine (Task 9).

Disadvantages:
1. **No separate control or pace for the chart and the configuration.** Because `dev` follows `main`, a template refactor reaches dev as soon as it merges, together with any values change. Anyone who can merge a chart change can also change staging's `targetRevision`, and the repository cannot express "only this team promotes staging". Separate repositories, or a separate values source (bonus Task 10), would allow both.
2. **Argo CD fetches much more than it needs.** The repo-server must clone the whole repository, including the other assignments' history, to read one folder. Every commit to any assignment moves `main`, so the four Applications that follow `main` (`root`, `platform-dev`, `platform-staging`, `tasktracker-dev`) fetch and re-render it, even when nothing in `assignment-4/` changed. On a slow link this made the first clone time out, and I had to raise the repo-server and controller timeouts to 15 minutes (`bootstrap/argocd/argocd-repo-server-patch.yaml`, `argocd-cmd-params-cm-patch.yaml`).

**(b)** What is not under GitOps control, and how a production team usually handles each:

| Outside GitOps | Why | Usual production practice |
|---|---|---|
| The bootstrap layer (Argo CD install and patches) | Something has to install the tool that applies Git | Installed by the cluster-provisioning pipeline (Terraform or Cluster API), after which Argo CD usually manages its own installation from Git, or a central management cluster's Argo CD installs it. |
| The `root` Application and `platform` project | They must exist before Argo CD reads anything | Created by the same provisioning step, often with the `argocd-apps` Helm chart, or generated by an ApplicationSet in a management cluster. |
| The sealing key | Committing it would make every SealedSecret readable | Kept in a managed secret store or KMS with restricted access and automatic backups, or Sealed Secrets is replaced by External Secrets Operator reading from Vault or a cloud secrets manager. |
| Database contents | Git versions configuration, not data | Scheduled backups (`pg_dump`, volume snapshots or Velero) with regularly tested restores, or a managed database service. Schema migrations are versioned in Git, but the rows are not. |

The kind cluster itself (`kind create cluster`) and the container images (built and pushed outside this repository) are also outside the loop. In production they belong to infrastructure-as-code and the CI pipeline.

**What the Task 9 rebuild showed** (`docs/evidence.md`, 9.1-9.8). From deleting the old cluster to a fresh key backup took 7 min 46 s (03:09:44 to 03:17:30). Four things had to be done by hand, which are exactly the rows of the table above:
1. Create the cluster.
2. Restore the sealing key before the controller existed. The certificate fingerprint was the same before and after, and the controller logged `registered private key` instead of generating a new one.
3. Apply `bootstrap/argocd` and `bootstrap/root`.
4. Sync staging once, because its policy is manual.

Everything else came from Git, in wave order: `sealed-secrets` Healthy at +0:27, `platform-*` at +0:29 (the SealedSecrets from Git decrypted with the restored key), `tasktracker-dev` at +2:43. Two things did not come back:
- **The database rows.** Both environments restarted from the seed data, so the tasks created before the rebuild are gone.
- **The `reviewer` password.** It is not in Git, so `reviewer` can log in again only after `argocd account update-password --account reviewer`. The admin password is also new, because `argocd-initial-admin-secret` is generated per installation.

Both gaps are the "outside GitOps" rows of the table, seen in practice.
