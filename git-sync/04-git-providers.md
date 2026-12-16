# 4. Git providers: tokens and webhooks

[← Contents](README.md)

This page gives the exact token rights and webhook settings for each
provider. Use the values in the **Git connection** form
([Connect a project, step 2](03-connect-a-project.md#step-2-create-a-git-connection)).

## GitLab (gitlab.com and self-managed)

### Token

Use a **project access token** (recommended) or a group access token.

1. In the project, open **Settings → Access tokens**.
2. Click **Add new token**.
3. Set:
   - **Role:** *Maintainer*;
   - **Scopes:** `api`, `write_repository`;
   - **Expiration date:** as your security policy requires. Put a reminder
     to replace the token before it expires.
4. Copy the token.

| Connection field | Value |
|---|---|
| Provider | GitLab |
| Host | `gitlab.example.com` (or `gitlab.com`) |
| API URL | `https://gitlab.example.com/api/v4` |
| Username | `oauth2` |
| Access token | the token |

### Webhook

1. In the project, open **Settings → Webhooks**.
2. Click **Add new webhook**.
3. Set:
   - **URL:** the **Webhook URL** from the Repository card in Git Sync;
   - **Secret token:** the webhook secret of the connection;
   - **Trigger:** *Push events* (all branches) and *Merge request events*;
   - **Enable SSL verification:** on.
4. Click **Add webhook**, then **Test → Push events**. The response must be
   `HTTP 200` or `HTTP 202`.

### Branch protection

1. Open **Settings → Repository → Protected branches**.
2. Protect `main`: **Allowed to merge** — *Maintainers* (or *Developers +
   Maintainers*); **Allowed to push and merge** — *No one* or *Maintainers*.
3. Optional: in **Settings → Merge requests**, set the number of required
   approvals. Set the same number in the deploy policy
   ([Deploy policy](08-deploy-policy.md)).

> **Two-way sync and protected branches.** With two-way sync, Git Sync
> commits changes made in Corezoid directly to the stage's branch. Give the
> token's user the right to push to that branch (for example, add it under
> **Allowed to push and merge**), or turn two-way sync off for the stage.
>
> **Restore and protected branches.** **Restore…** adds a commit directly to
> the production branch. If the token cannot push to the branch, the
> restore fails. Then roll back with a revert merge request instead
> ([Everyday work](05-everyday-work.md#roll-back-a-deployment)).

## GitHub (github.com)

### Token

Use a **fine-grained personal access token** for one repository, or a token
of a machine user.

1. Open **Settings → Developer settings → Personal access tokens →
   Fine-grained tokens → Generate new token**.
2. **Repository access:** *Only select repositories* — the repository of the
   project.
3. **Repository permissions:**

| Permission | Access | Needed for |
|---|---|---|
| Contents | Read and write | Commits, branches |
| Pull requests | Read and write | Open pull request, plan comments |
| Commit statuses | Read and write | Plan and deployment statuses |
| Checks | Read-only | Deploy policy: *CI must pass* |
| Metadata | Read-only | Always required by GitHub |

4. Copy the token.

| Connection field | Value |
|---|---|
| Provider | GitHub |
| Host | `github.com` |
| API URL | `https://api.github.com` |
| Username | `x-access-token` |
| Access token | the token |

### Webhook

1. In the repository, open **Settings → Webhooks → Add webhook**.
2. Set:
   - **Payload URL:** the **Webhook URL** from Git Sync;
   - **Content type:** `application/json`;
   - **Secret:** the webhook secret of the connection;
   - **Which events:** *Let me select individual events* — **Pushes** and
     **Pull requests**.
3. Click **Add webhook**. GitHub sends a *ping*. Check that it has a green
   tick in **Recent Deliveries**.

### Repository settings

- **Settings → General → Pull Requests:** turn off **Automatically delete
  head branches**. Otherwise GitHub deletes `develop` after each merge.
- **Settings → Branches:** add a protection rule (or a ruleset) for `main`
  with **Require a pull request before merging** and the number of required
  approvals.

## Gitea and Forgejo

### Token

1. Open **Settings → Applications → Manage access tokens**.
2. Set the scopes **repository: Read and write** and **issue: Read and
   write** (plan comments are issue comments).
3. Copy the token.

| Connection field | Value |
|---|---|
| Provider | Gitea / Forgejo |
| Host | `gitea.example.com` |
| API URL | `https://gitea.example.com/api/v1` |
| Username | the user of the token |
| Access token | the token |

### Webhook

1. In the repository, open **Settings → Webhooks → Add webhook → Gitea**
   (also for Forgejo).
2. Set:
   - **Target URL:** the **Webhook URL** from Git Sync;
   - **HTTP method:** `POST`; **POST content type:** `application/json`;
   - **Secret:** the webhook secret of the connection;
   - **Trigger on:** *Custom events* — **Push** and **Pull request**.
3. Click **Add webhook**, then **Test delivery**.

### Approvals

For the deploy policy, Git Sync counts only **official** reviews (by users
with write access, or by the approvers set in the branch protection). It
does not count stale or dismissed reviews.

## Other Git servers (Bitbucket, Azure DevOps, plain Git)

Choose **Other Git server (no API)** as the provider.

| Connection field | Value |
|---|---|
| Host | the Git server, for example `bitbucket.org` |
| API URL | empty |
| Username and Access token | the HTTPS credentials of the server, or an SSH key with its known_hosts line |

In this mode:

- Git Sync commits, reads branches and deploys as usual;
- there is no **Open pull request**, no plan comment and no commit status.
  Open merge requests in your Git hosting. Use **Plan** in Git Sync to see
  what a branch will change;
- there are no webhooks. Git Sync polls the branches of automatic stages at
  the check interval;
- the deploy policy can use deploy windows and the list of deployers, but not
  approvals and CI.

Full support for Bitbucket and Azure DevOps is planned.

## Servers in a private network

If your Git server is in a private network (for example
`gitlab.corp.local`), Git Sync must be allowed to connect to it. On Corezoid
Cloud, the Git server must be reachable from the internet. On a self-hosted
Corezoid, the administrator adds the host to the allowed list
([Administration](10-administration.md#network-access-to-git-servers)).

Git Sync always verifies TLS certificates and SSH host keys. For a server
with a certificate from a private certificate authority, contact your
administrator.

Next: [Everyday work →](05-everyday-work.md)
