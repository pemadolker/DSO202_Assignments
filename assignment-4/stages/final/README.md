<!--
=============================================================================
File        : assignment-4/README.md
Assignment  : DSO202 Assignment 4
Descriptor  : Unit IV 4.1-4.4 - GitOps delivery with Argo CD
Purpose     : What this folder is, the pinned versions, how to build the whole
              environment from an empty machine, cleanup, how credentials are
              handled, and the written answers Q1 to Q6.
=============================================================================
-->

# DSO202 Assignment 4: GitOps Delivery of the Task Tracker with Argo CD

**Student:** Pema Dolker (02230294)
**Module:** DSO202 Scaling, Orchestration, Monitoring & Observability (Unit IV)

## 1. Purpose

In Assignments 1 to 3 the Task Tracker reached the cluster because I ran `kubectl apply` or `helm install`. In this assignment I don't push anything into the cluster after bootstrap. Argo CD runs inside the cluster, reads this folder from GitHub and makes the cluster match it. A release is a commit, a rollback is a `git revert`, and the whole environment can be rebuilt from this folder plus one backed-up key.

Command output for every task is in [`docs/evidence.md`](docs/evidence.md).

## 2. Where things are

The brief asks for a separate repository named `dso202-gitops`. I had already submitted the link to the `assignment-4/` folder of my `DSO202_Assignments` repository, so the whole assignment lives in this folder instead, with the same layout as section 7 of the brief. Two things change because of that, and nothing else:

- Every Argo CD object uses the repository URL `https://github.com/pemadolker/DSO202_Assignments.git`, spelled the same way in every file, and paths start with `assignment-4/` (for example `path: assignment-4/argocd` in the root Application). Value file paths in the Helm Applications are relative to the chart, so `../../environments/<env>/values.yaml` still works.
- `assignment-4/.gitignore` (Listing 1) was the first file of this assignment to be committed, before any other A4 file. The repository root `.gitignore` already ignored `*.key` from Assignment 2. The tags `v1.0.0`, `v1.1.0` and `v1.2.0` are on the whole repository.

```
assignment-4/
├── README.md, .gitignore
├── cluster/kind-cluster.yaml          kind config (one node, host port 30080)
├── bootstrap/                         applied by hand, once per cluster
│   ├── argocd/                        Argo CD v3.5.6 via Kustomize + 2 ConfigMap patches
│   └── root/                          platform AppProject + root Application
├── argocd/                            watched by the root Application
│   ├── projects/dso202.yaml           workload AppProject (wave -3)
│   └── applications/                  sealed-secrets (-2), platform-* (-1), tasktracker-* (0)
├── platform/{dev,staging}/            namespace, quota + limits, RBAC, SealedSecret
├── charts/tasktracker/                the A3 chart, changed to meet contract C1-C11
├── environments/{dev,staging}/values.yaml   everything that differs per environment
└── docs/evidence.md, docs/img/        evidence
```

| | dev | staging |
|---|---|---|
| Namespace | `dso202-dev` | `dso202-staging` |
| Git revision | branch `main` | a tag (`v1.0.0`, later `v1.1.0`, `v1.2.0`) |
| Sync | automated, prune + self-heal | manual |
| Frontend | `http://localhost:30080` (NodePort, mapped by kind) | NodePort 30081, reached with `kubectl port-forward` |

## 3. Pinned versions

| Component | Version |
|---|---|
| Argo CD (manifest in `bootstrap/argocd/kustomization.yaml`) | v3.5.6 |
| argocd CLI | v3.5.6 |
| Sealed Secrets Helm chart | 2.20.0 (controller 0.40.0) |
| kubeseal CLI | v0.40.0 |
| Task Tracker images | `pdolker/dso202-{frontend,backend,db}:1.0` (amd64 rebuilds of the tutor images, approved in A1; see the root README) |
| Smoke test image | `busybox:1.37` |
| kind, kubectl, Helm | as in Practical 1 and Assignment 3 |

No `latest`, `stable`, `master` or `HEAD` is used as a version anywhere. `values.schema.json` only accepts the image tags `1.0` and `1.1`.

## 4. How the delivery works

1. By hand, once: Argo CD itself (`bootstrap/argocd`) and the `platform` project plus the `root` Application (`bootstrap/root`).
2. The root Application reads `assignment-4/argocd/` and creates everything else in sync-wave order: the `dso202` project (-3), the Sealed Secrets controller (-2), the two platform Applications (-1), then the two Task Tracker Applications (0). The health check restored in `argocd-cm` makes the root wait for each wave to be Healthy.
3. Inside the chart the waves are database (0), backend (1), frontend (2), and a PostSync smoke-test Job calls `GET /api/tasks` through the backend Service after every sync.

## 5. Building everything from an empty machine

This is the sequence I used in Task 9. Tools needed: Docker, kind, kubectl, Helm, git, `argocd` v3.5.6 and `kubeseal` v0.40.0. Run from the repository root unless stated.

```bash
git clone https://github.com/pemadolker/DSO202_Assignments.git
cd DSO202_Assignments/assignment-4

# 1. Cluster
kind create cluster --name dso202-gitops --config cluster/kind-cluster.yaml

# 2. Sealing key FIRST, before the controller exists (backup kept outside Git).
#    Skip on a first-ever install; the controller then makes a new key and
#    platform/*/tasktracker-credentials.sealed.yaml must be sealed again.
kubectl create namespace sealed-secrets
grep -v -E "^\s*(resourceVersion|uid|creationTimestamp):" ~/dso202-keys/sealing-key.backup.yaml | kubectl apply -f -

# 3. Argo CD (server-side: the ApplicationSet CRD is too big for client-side apply)
kubectl apply -k bootstrap/argocd --server-side --force-conflicts
kubectl wait --for=condition=Available deployment --all -n argocd --timeout=300s
kubectl rollout status statefulset/argocd-application-controller -n argocd --timeout=300s

# 4. The platform project and the root Application. Nothing else is applied by hand.
kubectl apply -f bootstrap/root
kubectl get applications -n argocd -w        # wait for the waves

# 5. Sign in (port-forward in its own terminal) and sync staging, which is manual
kubectl port-forward svc/argocd-server -n argocd 8080:443
argocd admin initial-password -n argocd
argocd login localhost:8080 --username admin --insecure
argocd app sync tasktracker-staging

# 6. Use it
#    dev:     http://localhost:30080  (the page calls the API on localhost:8090)
kubectl port-forward -n dso202-dev svc/tasktracker-backend 8090:8080
#    staging: http://localhost:8081   (API on localhost:8091)
kubectl port-forward -n dso202-staging svc/tasktracker-frontend 8081:8080
kubectl port-forward -n dso202-staging svc/tasktracker-backend 8091:8080
```

The reviewer account password is not in Git; after a rebuild it is set again with `argocd account update-password --account reviewer`.

## 6. Cleanup

```bash
kind delete cluster --name dso202-gitops
```

Deleting the cluster removes everything, including the database contents. To remove only the apps but keep Argo CD, delete the root Application (`kubectl delete application root -n argocd`); its finalizer deletes every child Application and their objects. That is why the root is never deleted casually. The namespaces carry `Prune=false`, so they stay and have to be deleted by hand.

## 7. How credentials are handled

- The chart never renders a Secret (C3). Pods read `tasktracker-credentials`, a Secret created inside each namespace by the Sealed Secrets controller.
- I typed the values into `secrets-plain/dev.env` and `secrets-plain/staging.env` in an editor (not on the command line, so they are not in shell history). `secrets-plain/` is in `.gitignore`. Each file was sealed for its own namespace with `kubectl create secret ... --dry-run=client -o yaml | kubeseal --format yaml`, so the plaintext Secret was never written to disk, and then the `.env` files were deleted. The values are in my password manager.
- Only `platform/<env>/tasktracker-credentials.sealed.yaml` is committed. Dev and staging have different passwords and are sealed separately (strict scope).
- The controller's private key is backed up in `~/dso202-keys/` (outside the repository, `chmod 600`) and was backed up again after the rebuild.
- `.gitignore` is not the proof. The proof is in evidence 4.5: every credential value was searched for in the whole history and nothing was found.

## 8. Chart contract

The table with where each of C1 to C11 is satisfied is in evidence section 1.2.

## 9. Written answers

### Q1. Why is `platform` applied by hand while `dso202` is created by the root, and what is the risk if `dso202` could deploy into `argocd`?

The root Application belongs to the `platform` project, and an Application can only be created if its project already exists. So `platform` has to be there before the root, which means it cannot come from the root: it is part of the bootstrap, like Argo CD itself. It is also the administrator-level project (any cluster-scoped kind, and the only one allowed to write into `argocd`), so keeping it in the small hand-applied layer means a normal commit under `argocd/` cannot quietly widen it. `dso202` has nothing special about it, so it is just another file under `argocd/`. That way it is declarative and versioned like everything else, and a change to its limits shows up in Git history and goes through review.

If `dso202` were allowed to deploy into the `argocd` namespace, the workload chart would become an admin backdoor. Argo CD treats Application and AppProject objects in its own namespace as configuration, so a commit to the chart could create an Application in the `platform` project and deploy anything anywhere. Even with my whitelist, ConfigMap is allowed, so the chart could overwrite `argocd-rbac-cm` and give any account admin. The kind restrictions and namespace limits on `dso202` would mean nothing then. This is why only `platform` may target `argocd`.

### Q2. What does strict scope prevent, what is lost if the sealing key is lost, and what must be done?

With strict scope, the SealedSecret's name and namespace are part of the encryption. The ciphertext can only be decrypted into a Secret with that exact name in that exact namespace. So someone who can commit but cannot read secrets can't copy the dev SealedSecret into `dso202-staging`, or rename it so a different workload mounts it, and get the controller to decrypt it for them. It is also why I had to seal dev and staging separately.

If the sealing key is lost, every SealedSecret in Git is useless: a new controller makes a new key pair and cannot decrypt anything sealed with the old public key (the status says `no key could decrypt secret`). Secrets that were already decrypted in a running cluster keep working until that cluster is gone, but a rebuild like Task 9 fails at the platform wave. What has to be done: take the real values from the password manager (they are not recoverable from Git, which is the point), seal them again against the new controller's certificate for each namespace, commit the new `*.sealed.yaml` files, and take a new key backup. If the key was leaked rather than lost, the database passwords themselves must also be changed, because anyone with the old key can decrypt the old files that stay in Git history.

### Q3. What is the difference between Synced and Healthy? An example of Synced but not Healthy.

Sync status compares Git with the cluster: Synced means the live objects match what the chart renders from Git. Health says whether those objects actually work: a Deployment whose Pods are Ready is Healthy, one still rolling out is Progressing, one past its `progressDeadlineSeconds` is Degraded. They are independent. An Application can match Git perfectly and still not work, or work fine while someone has changed it by hand (Healthy but OutOfSync).

Example from Task 5 (evidence 5.5): before the first staging sync, the `root` Application was **Synced**, because every child Application object in the cluster matched the files in `argocd/`. But its health was **Progressing**, because `tasktracker-staging` had never been synced and was OutOfSync/Missing, and the health check restored in `argocd-cm` passes the child's health up to the root. After `argocd app sync tasktracker-staging` the root became Healthy without any change to its own sync status. Task 7 Part B is another example: after the backend 1.1 commit, `tasktracker-dev` was Synced (the new image tag was applied exactly as in Git) but Degraded, because the new backend Pod never became Ready and the Deployment passed its 120-second progress deadline (evidence 7.4).

### Q4. What does Argo CD RBAC control, what does Kubernetes RBAC control, and where is each configured? What changes in `policy.csv` with SSO?

Argo CD RBAC decides what a user of Argo CD (UI, CLI or API) may do with Argo CD objects: which Applications and projects they can see, whether they can sync, delete or read logs, and so on. It is configured in the `argocd-rbac-cm` ConfigMap (`policy.default` and `policy.csv`, in `bootstrap/argocd/argocd-rbac-cm-patch.yaml`), with the accounts themselves in `argocd-cm`, and projects can have their own roles. Argo CD then does the actual work in the cluster with its own ServiceAccounts, so the `reviewer` user needs no Kubernetes permissions at all.

Kubernetes RBAC decides what a Kubernetes identity (a user certificate or a ServiceAccount) may do through the API server, for example `kubectl get pods` or reading a Secret. It is configured with Role/ClusterRole and RoleBinding/ClusterRoleBinding objects, like my A2 `readonly-sa` with the `namespace-reader` Role, which here is delivered from `platform/<env>/rbac.yaml`.

With SSO, people would sign in through the organisation's identity provider (configured in `argocd-cm`, with `dex.config` or `oidc.config`) instead of local accounts, so `accounts.reviewer` would be removed. In `policy.csv` the rules would be written for roles instead of the user name, and identity provider groups would be mapped to them with `g` lines, for example:

```
p, role:dso202-viewer, applications, get, dso202/*, allow
p, role:dso202-viewer, projects, get, dso202, allow
p, role:dso202-viewer, logs, get, dso202/*, allow
g, dso202-reviewers, role:dso202-viewer
```

`scopes` in `argocd-rbac-cm` would include `groups` so the group claim from the token is used. Access is then managed by adding people to the group in the identity provider, not by editing Argo CD.

### Q5. Why is `argocd app rollback` refused, what is the GitOps equivalent, and why `git revert` instead of deleting the bad commit?

`tasktracker-dev` has automated sync. A rollback would deploy an older revision while Git still says the bad one, so the Application would be OutOfSync and automated sync would put the bad revision straight back. Argo CD therefore refuses to roll back an Application with automated sync enabled (evidence 7.6). It would also break the rule that the cluster only ever shows what Git says.

The GitOps equivalent is to change Git: `git revert <bad-commit>` makes a new commit that undoes the bad one, it goes through a pull request like any change, and Argo CD pulls it and syncs dev back to the old backend.

Revert is better than deleting the commit (reset and force-push) because history is shared and supposed to be immutable (principle 2). A force-push rewrites `main` under everyone who has cloned it, removes the record of what was deployed and when, and leaves Argo CD's history pointing at a commit that no longer exists on the branch. With a revert, the bad commit, the revert and the fix are all visible, so the history explains the incident and every state of dev can be traced to a commit.

### Q6 (a). One repository for the chart and the environment configuration: two advantages and two disadvantages

Advantages:
- One place and one URL. Every Application and both projects use the same `sourceRepos` entry, and one tag (`v1.1.0`) fixes the chart, the values and the platform files together, so staging at a tag is exactly reproducible.
- A change that needs both a template change and a values change is one pull request and one commit, so it can't be half-deployed, and it is easy to follow for a project of this size.

Disadvantages:
- No separation of permissions or speed. Anyone who can change the chart can also change environment values and the files under `argocd/` (which create and delete Applications), and every commit to `main` (even a README or evidence edit) is a new revision that dev reconciles. In my case the repository also holds Assignments 1 to 3.
- The chart and the configuration can't be versioned separately. Staging's tag pins the chart and the values together, so I can't move staging to a new values file without also taking every chart change made since the last tag. The multi-source Application in Task 10 is one way around this.

### Q6 (b). What is not under GitOps control after the rebuild, and how a production team usually handles it

- **The bootstrap layer** (the Argo CD installation and its two ConfigMap patches; Task 6 showed a policy change needed a manual re-apply): teams usually let Argo CD manage itself after the first install, with an Application pointing at `bootstrap/argocd`, or install it from a pipeline or Terraform.
- **The root Application and the `platform` project**: applied once per cluster by a bootstrap script or Terraform/cluster-provisioning tool, kept tiny, and protected by review because they have admin rights.
- **The sealing key**: kept in a secrets manager or vault with access logging (or replaced by an external secrets operator reading from a cloud secret store), with backups and a re-sealing procedure for key renewal.
- **The database contents**: handled with scheduled backups (for example `pg_dump` or volume snapshots) stored outside the cluster, or a managed database service, with restores tested regularly.
- **Passwords of Argo CD accounts** (the new admin password and the reviewer password after a rebuild): replaced by SSO in production, and the initial admin account disabled.
