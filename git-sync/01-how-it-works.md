# 1. How Git Sync works

[← Contents](README.md)

## Stages and branches

A Corezoid project has stages, for example *develop* and *production*. In
Git Sync, you connect each stage to a branch of a Git repository. A
connected stage has one of two **directions**:

| Direction | What Git Sync does | Typical stage |
|---|---|---|
| **Edited in Corezoid — commit changes to Git** | Copies the stage to its branch. You edit the stage in the Corezoid editor. | develop |
| **Managed from Git — apply the branch to this stage** | Makes the stage match its branch. Nobody edits the stage by hand. The stage must be **read-only** in Corezoid. | test, pre, production |

A stage that is not connected is not kept in Git. Git Sync does not touch it.

## The release cycle

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant CZD as Corezoid: develop
    participant GS as Git Sync
    participant Git as Git hosting
    actor Rev as Reviewer
    participant CZP as Corezoid: production

    Dev->>CZD: Edit and deploy processes
    Dev->>GS: Commit to Git
    GS->>CZD: Read the stage
    GS->>Git: Commit to branch develop (author: the developer)
    Dev->>GS: Open pull request
    GS->>Git: Merge request develop → main
    Git-->>GS: Webhook: merge request opened
    GS->>Git: Comment with the plan, commit status
    Rev->>Git: Review the diff and the plan, approve, merge
    Git-->>GS: Webhook: push to main
    GS->>CZP: Save a backup version
    GS->>CZP: Apply the changes
    GS->>Git: Commit status corezoid/production: deployed
```

1. **Develop.** You edit and deploy processes in the Corezoid editor, as
   before.
2. **Commit.** **Commit to Git** saves the develop stage to its branch. Each
   process is a separate JSON file. The commit has you as its author and
   lists what changed. In automatic mode, Git Sync commits each change by
   itself.
3. **Merge request.** **Open pull request** opens a merge request from the
   develop branch to the production branch. Git Sync adds a comment with the
   **plan**: which processes, folders, aliases and variables production will
   get, change or lose. It also sets a commit status named after the target stage, for example
   `corezoid/production`.
4. **Review.** A reviewer reads the diff (one file for each process) and the
   plan, then approves and merges.
5. **Deploy.** The merge triggers the deployment. Git Sync saves a backup
   version of the production stage, then applies the branch. In automatic
   mode this happens within seconds. In manual mode, press **Apply from
   Git**.
6. **Rollback, if necessary.** Choose an earlier deployment and press
   **Restore…**, or revert the merge in Git. See
   [Everyday work](05-everyday-work.md#roll-back-a-deployment).

## What is in Git and what is not

| In Git | Not in Git |
|---|---|
| Processes and state diagrams, including the source of code nodes | Variable **values** (often secrets) |
| Folders | Access rights and sharing |
| Dashboards | API keys |
| Aliases | Tasks, counters, history, statistics |
| Variable **definitions** (name, type, scope) | |

Each stage keeps its own variable values in Corezoid. See
[Variables and secrets](07-variables-and-secrets.md).

## How a deployment is safe

- **All or nothing.** Corezoid applies the changes of one deployment as a
  whole. If Corezoid rejects a change, nothing is applied. The job shows the
  reason, and the merge request gets a failed status.
- **A backup first.** Before each deployment, Git Sync saves a version of the
  stage in the project's versions in Corezoid. The last three backups are
  kept.
- **No retries of a bad commit.** Git Sync does not apply a rejected commit
  again. Fix it with a new commit or a revert.
- **Two-way sync** (stages managed from Git). A change made in production
  in Corezoid, also with Corezoid's own **Merge** from develop, goes to the
  production branch as a commit. A commit in Git comes to the stage, as
  always. If the same object changed in both places, Git Sync stops and asks
  which version to keep. Develop stays one-way: Corezoid → Git. See
  [Everyday work](05-everyday-work.md#two-way-sync).
- **Drift detection.** If two-way sync is off and somebody changes a stage
  managed from Git by hand, Git Sync shows the state **drift**. **Apply from
  Git** restores the stage.
- **Only the kept folders.** If you keep only some folders in Git, a
  deployment changes only those folders.

## Automatic and manual mode

Each connected stage has the **Automatic** setting.

| Direction | Automatic on | Automatic off |
|---|---|---|
| Edited in Corezoid | Git Sync commits the stage when it changes. | You press **Commit to Git**. |
| Managed from Git | Git Sync applies new commits of the branch: at once with a webhook, or at the next periodic check. | You press **Apply from Git**. |

Without a webhook, Git Sync checks each automatic stage periodically. The
default interval is 5 minutes. You can set another interval for each stage.

## Git providers

| Provider | Merge requests, plan comments, statuses, webhooks | Deploy policy: approvals and CI |
|---|---|---|
| GitLab (gitlab.com and self-managed) | Yes | Yes |
| GitHub (github.com) | Yes | Yes |
| Gitea, Forgejo | Yes | Yes |
| Other Git server (Bitbucket, Azure DevOps, plain Git over HTTPS or SSH) | No: open merge requests in your Git hosting. Git Sync polls the branches. | No |

Next: [Before you start →](02-before-you-start.md)
