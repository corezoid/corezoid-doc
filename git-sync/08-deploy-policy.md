# 8. Deploy policy

[← Contents](README.md)

A deploy policy sets the conditions for a deployment to a stage managed from
Git. Git Sync checks these conditions itself, in addition to the rules of
your Git hosting.

> **Beta.** The stage **Settings** show the policy, but you cannot edit it in
> the Corezoid interface yet. To set or change a policy, contact Corezoid
> support (Corezoid Cloud) or your administrator (self-hosted). Tell them the
> project, the stage and the rules from the table below.

## Rules

Each rule is off until it is set. A stage can have any combination.

| Rule | Effect |
|---|---|
| **Approvals** | A merge deploys only if its merge request has at least *N* approvals. |
| **Green CI** | A merge deploys only after the CI of the commit passed. |
| **Deploy windows** | Deployments happen only on the given days and hours, in the given time zone. |
| **Deployers** | Only the listed Corezoid users can click **Apply from Git** or **Restore**. |

The stage card shows the policy, for example:

```
Policy: 2 approval(s) of the merge request, green CI,
        deployments only during mon,tue,wed,thu 10:00–16:00 (Europe/Kyiv),
        manual deployments by 3 named user(s) only
```

The plan comment of each merge request into the stage also shows the
policy.

## How Git Sync counts approvals

Git Sync counts approvals strictly:

- only approvals of the **final version** of the merge request. A push after
  an approval makes the approval old;
- only by people with **write access** to the repository (GitLab: Developer
  or above; GitHub: write, maintain or admin; Gitea: official reviews);
- **never** the author's own approval;
- a later *changes requested* from the same reviewer withdraws the approval.

Approvals and CI need a GitLab, GitHub or Gitea connection. With *Other Git
server*, only deploy windows and deployers are available.

## How Git Sync checks CI

The commit must have passed CI: GitLab pipelines and commit statuses, GitHub
checks and statuses, Gitea statuses. Git Sync ignores its own statuses
(`corezoid/…`). A CI that is still running counts as not passed yet.

## What happens when a rule is not met

| Deployment | Result |
|---|---|
| Automatic (after a merge) | The deployment **waits**. The stage shows *pending* and the reason, for example *commit 9be04d11c2a4 waits: needs 2 approval(s); merge request 12 has 1*. Git Sync checks again at each periodic check and deploys when the rules are met, for example when the deploy window opens. |
| Manual (**Apply from Git**) | Git Sync **refuses** and shows the reason. |
| **Restore** | Approvals, CI and windows **do not hold** a restore. It is the emergency way back to a version that ran before. The list of deployers applies. |

While a deployment waits, Git Sync does not touch the stage.

## Deploy windows

A window has days of the week and a time range, for example *Monday to
Thursday, 10:00–16:00*, in a time zone (for example `Europe/Kyiv`; `UTC` by
default).

- The end time is not included: 16:00 means "until 15:59".
- A window cannot pass midnight. For a night window, set two windows:
  *22:00–23:59* and *00:00–06:00* of the next day.
- A merge outside a window deploys automatically when the next window opens.

## Who can change a policy

Changing the settings of a stage managed from Git, including its policy,
needs the right to **unlock** that read-only stage in Corezoid. The
**Activity** list records each change.

## Recommended policies

| Stage | Suggested policy |
|---|---|
| test | None. Fast feedback. |
| pre | Green CI. |
| production | 1–2 approvals, green CI, a deploy window in working hours, a short list of deployers. |

Set the same number of approvals in your Git hosting's branch protection.
Then your Git hosting blocks the merge, and Git Sync also checks it before the
deployment.

Next: [What Git Sync writes to Git →](09-repository-format.md)
