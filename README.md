# DataAgent remediation repo

DataAgent opens a pull request here for each new incident it has a fix for:
one short script of `kubectl` steps. **Merging the PR is the approval.** A
GitHub Actions workflow in this repo then runs the script once against your
cluster and reports the result to DataAgent.

- DataAgent stores no AWS keys and puts no secret in this repo. The workflow
  signs in to AWS with its own GitHub OIDC token, which your IAM role accepts
  only from this repo's `dataagent-remediation` environment, on the default
  branch.
- DataAgent's GitHub App can open and close PRs here. It cannot merge them.
- The workflow's Kubernetes access is one ClusterRole you apply
  (`setup/k8s-remediator.yaml`): it can change deployments and statefulsets,
  and cannot delete, read Secrets or exec into pods itself. Changing a
  deployment still changes what its pods run, mount and run as, including
  which Secrets and service account they get. So a merged script can reach
  whatever those pods can, and **your review is the real limit**: approve a
  script only after reading each command.

Create your own copy with **Use this template**. DataAgent's onboarding wizard
(Integrations, GitHub) walks through the steps below and checks each one.

## What's in the repo

| Path | What it is |
|---|---|
| `.dataagent/repo.yaml` | Marks the repo for DataAgent. Its settings are written by DataAgent's setup PR |
| `.github/workflows/dataagent-remediate.yml` | Runs each merged script, once |
| `.github/workflows/dataagent-validate.yml` | Read-only connection check, run by DataAgent while connecting, or by you |
| `.github/actions/install-dataagent-cli/action.yml` | The pinned DataAgent CLI version and its sha256 hashes, used by both workflows |
| `.github/dependabot.yml` | Keeps the workflows' pinned third-party actions current |
| `setup/k8s-remediator.yaml` | The ClusterRole that is the workflow's whole Kubernetes access |
| `incidents/<incident>/<plan>/incident.yaml` | DataAgent's record of the incident. Don't edit it |
| `incidents/<incident>/<plan>/remediate.sh` | The script. You may edit, delete or add steps in the PR |

A merged directory stays in the repo as the record of what ran. Never put a
secret in a script: the repo's history keeps it.

## Before you start

- **GitHub Team or Enterprise.** Environment branch rules and branch rules on
  a private repo need a paid plan.
- **An org owner** to install DataAgent's GitHub App.
- **A private repo.** Scripts and incident summaries are your data.
- **An EKS cluster already connected to DataAgent**, whose authentication mode
  includes `API` (`aws eks describe-cluster --name <cluster> --query
  cluster.accessConfig.authenticationMode` prints `API` or
  `API_AND_CONFIG_MAP`).
- **Rights to deploy a CloudFormation stack** that creates an IAM role.

## Setup

### 1. Create the repo

**Use this template**, then **Create a new repository**: owner your org,
visibility **Private**.

### 2. Install the GitHub App

From DataAgent (Integrations, GitHub, **Connect GitHub**), install the App on
**Only select repositories**, choosing this repo. If you are not an org owner,
GitHub sends the request to one.

### 3. AWS: the CloudFormation stack

Use the quick-create link from the wizard; it fills in the parameters. Deploy
it in the **cluster's region**. It creates:

- the account's IAM OIDC provider for GitHub, unless you set
  `CreateGitHubOidcProvider` to `false` because the account already has one
  (`aws iam list-open-id-connect-providers` lists
  `token.actions.githubusercontent.com`);
- the IAM role `dataagent-remediation`, which only this repo's
  `dataagent-remediation` environment can assume, and which may only call
  `eks:DescribeCluster` on your cluster;
- an EKS access entry mapping that role to the Kubernetes group
  `dataagent-remediator`, with no EKS access policy.

The role trusts GitHub's immutable OIDC subject, which names this repo and
your org by their numeric ids as well as their names (the link fills both
in). A repo deleted and re-created under the same name gets a new id, so it
cannot inherit the role.

Every repo created since 2026-07-15 uses this subject by default. Check yours;
the prefix must show both ids, like `repo:acme@123/incidents@456`:

```bash
gh api repos/<org>/<repo>/actions/oidc/customization/sub
```

If it shows no ids (an older repo), or your org has customised its OIDC
subject claim, the role refuses this repo's token. Set the repo to the default
immutable subject:

```bash
gh api -X PUT repos/<org>/<repo>/actions/oidc/customization/sub \
  -F use_default=true -F use_immutable_subject=true
```

**Renaming** the repo or the org changes the subject: update the stack with
the new `GitHubOrg` or `GitHubRepo` afterwards, or the role refuses the token.

### 4. Kubernetes access

Cluster-wide, the default (RBAC cannot leave one namespace out of a
ClusterRoleBinding):

```bash
kubectl apply -f setup/k8s-remediator.yaml
```

Only some namespaces: apply the ClusterRole alone, then bind it in each one.

```bash
kubectl apply -f setup/k8s-remediator.yaml -l app.kubernetes.io/component=rules
kubectl create rolebinding dataagent-remediator -n <namespace> \
  --clusterrole=dataagent-remediator --group=dataagent-remediator
```

Moving from cluster-wide to namespaced later also needs
`kubectl delete clusterrolebinding dataagent-remediator`. DataAgent opens PRs
only for incidents in namespaces the role covers.

### 5. Repo settings

These need a repo admin. Set `REPO` first, for example `REPO=acme/incidents`.

**Environment `dataagent-remediation`, default branch only.** The IAM role
trusts only jobs in this environment, and the environment lets only `main`
run them, so only merged code can act. Allow "Selected branches" with just
your default branch; not "Protected branches", which would admit any other
protected branch.

```bash
gh api -X PUT "repos/$REPO/environments/dataagent-remediation" --input - <<'EOF'
{"deployment_branch_policy": {"protected_branches": false, "custom_branch_policies": true}}
EOF
gh api -X POST "repos/$REPO/environments/dataagent-remediation/deployment-branch-policies" \
  -f name=main -f type=branch
```

**Branch rule on the default branch.** A ruleset (recommended) or classic
branch protection, with:

- at least **1 approval**;
- **Require approval of the most recent reviewable push**
  (`require_last_push_approval`), so whoever pushed last cannot approve their
  own change. Dismissing stale approvals alone is not enough: one person
  could push a changed script and then approve it;
- **no bypass list.** DataAgent cannot read a ruleset's bypass list, but it
  checks hourly for bypassed pushes to the default branch and pauses the
  integration when it finds one;
- with classic branch protection, also **Do not allow bypassing the above
  settings** (`enforce_admins`), since repo admins bypass classic protection
  by default. DataAgent's validation fails without it.

```bash
gh api -X POST "repos/$REPO/rulesets" --input - <<'EOF'
{
  "name": "dataagent-remediation",
  "target": "branch",
  "enforcement": "active",
  "bypass_actors": [],
  "conditions": {"ref_name": {"include": ["~DEFAULT_BRANCH"], "exclude": []}},
  "rules": [
    {"type": "deletion"},
    {"type": "non_fast_forward"},
    {"type": "pull_request", "parameters": {
      "required_approving_review_count": 1,
      "require_last_push_approval": true,
      "dismiss_stale_reviews_on_push": true,
      "require_code_owner_review": false,
      "required_review_thread_resolution": false
    }}
  ]
}
EOF
```

**Approvals by bots never count.** DataAgent accepts a merge only with an
approval of the exact script, by a person with write access who pushed
nothing to the PR. Leave "Allow GitHub Actions to create and approve pull
requests" off, and don't let Copilot or another bot approve PRs here:

```bash
gh api -X PUT "repos/$REPO/actions/permissions/workflow" \
  -f default_workflow_permissions=read -F can_approve_pull_request_reviews=false
```

**Optional:** make the **DataAgent / incident files** check required, so a PR
that edits files outside its own incident directory cannot merge.

### 6. Merge DataAgent's setup PR

DataAgent opens a PR filling in `.dataagent/repo.yaml` (`role_arn`,
`eks_cluster`, `aws_region`, `api_url`). Review and merge it like any other:
it is also the first test of your approval rule.

### 7. Validate

DataAgent runs **DataAgent validate** and shows each check with a fix hint.
You can run it yourself:

```bash
gh workflow run dataagent-validate.yml -R "$REPO"
```

Its summary lists what the role may do. With the cluster-wide binding, every
`get`, `list`, `watch`, `patch` and `update` answers `yes`, and
`delete pods`, `get secrets` and `create pods --subresource=exec` answer `no`.

## Runners

`ubuntu-latest` works for a cluster with a public API endpoint. For a private
endpoint, use a self-hosted runner inside the VPC (Actions Runner Controller
or AWS CodeBuild) and set the repo variable `DATAAGENT_RUNNER` to its label.
A self-hosted runner needs Linux on x64 or arm64, with `bash`, `curl`,
`tar`, `sha256sum`, `yq` (v4), the AWS CLI v2, `kubectl` and `git`.

## Your default branch is not main

Change `branches: [main]` in `dataagent-remediate.yml` and the environment's
allowed branch to your default branch.

## Argo CD and Flux

DataAgent opens no PR for a workload that Argo CD or Flux manages: the
controller would revert the fix. It recognises an Argo CD workload by the
`argocd.argoproj.io/tracking-id` annotation, so use annotation tracking
(`application.resourceTrackingMethod: annotation` in `argocd-cm`, the default
since Argo CD 3.0). With label tracking DataAgent cannot tell who owns a
workload and opens no PR for it either.

## Upgrading the DataAgent CLI

The workflows install a pinned CLI version and check its download against
sha256 hashes written in this repo, so a release changed after you pinned it
cannot run here.
DataAgent's integration page says "CLI update available" when a newer
version is needed. To upgrade:

1. Pick the version from the
   [releases](https://github.com/data-agent-co/homebrew-tap/releases), for
   example `1.5.0`.
2. Download the two Linux archives and hash them yourself:

   ```bash
   V=1.5.0
   gh release download "v$V" -R data-agent-co/homebrew-tap -p "dataagent_${V}_linux_*.tar.gz"
   sha256sum dataagent_${V}_linux_amd64.tar.gz dataagent_${V}_linux_arm64.tar.gz
   ```

   Compare them with the release's `checksums.txt`; they must match.
3. In a PR, set `DATAAGENT_CLI_VERSION`, `DATAAGENT_CLI_SHA256_LINUX_AMD64`
   and `DATAAGENT_CLI_SHA256_LINUX_ARM64` in
   `.github/actions/install-dataagent-cli/action.yml`, then merge it. Both
   workflows use that action.
4. Run **DataAgent validate** to confirm.

A wrong hash fails the install step with both hashes in the log, and nothing
runs.

## When something fails

| Symptom | Likely cause |
|---|---|
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | The job is not in the `dataagent-remediation` environment, runs on another branch, the stack was deployed for another org or repo (name or id), the repo or org was renamed since, or the repo does not use the default immutable OIDC subject (step 3) |
| `No OpenIDConnect provider found` | The stack ran with `CreateGitHubOidcProvider=false` in an account without GitHub's provider |
| `Incorrect token audience` | The account's existing GitHub provider does not list `sts.amazonaws.com` as a client ID: `aws iam add-client-id-to-open-id-connect-provider --open-id-connect-provider-arn <arn> --client-id sts.amazonaws.com` |
| `Branch "x" is not allowed to deploy to dataagent-remediation` | Working as intended: only the default branch can use the environment |
| `kubectl` says `Unauthorized` | No access entry for the role: the stack is in another region or account, or the cluster's authentication mode lacks `API` |
| `kubectl` says `forbidden` | The ClusterRole or its binding is missing, or the namespace is not bound |
| A merged PR ran nothing | Actions disabled, the workflow file missing, or the runner offline. DataAgent comments on the PR after 15 minutes |
