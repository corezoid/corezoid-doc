# 6. Environments: develop → test → pre → production

[← Contents](README.md)

A project can have more environments than develop and production. Git Sync
connects them into a **chain**. Each change moves along the chain, one
merge request for each step.

```mermaid
flowchart LR
    D["develop<br/>edited in Corezoid"] -- "Promote to test" --> T["test<br/>managed from Git"]
    T -- "Promote to pre" --> P["pre<br/>managed from Git"]
    P -- "Promote to production" --> PR["production<br/>managed from Git"]
```

| Stage | Direction | Branch | Promotes to |
|---|---|---|---|
| develop | Edited in Corezoid | `develop` | test |
| test | Managed from Git | `test` | pre |
| pre | Managed from Git | `pre` | production |
| production | Managed from Git | `main` | — none — |

## Set up a chain

Connect the stages **from production upwards**. A stage can promote only to
a stage that is already managed from Git.

1. Connect **production**: branch `main`, *Managed from Git*, **Promotes to**
   *— none —*.
2. Connect **pre**: branch `pre`, *Managed from Git*, **Promotes to**
   *production*.
3. Connect **test**: branch `test`, *Managed from Git*, **Promotes to** *pre*.
4. Connect **develop**: branch `develop`, *Edited in Corezoid*, **Promotes
   to** *test*.
5. Make test, pre and production **read-only** in Corezoid.
6. Click **Commit to Git** on develop.

Git Sync refuses a chain with a loop.

## How the branches start

When a branch does not exist yet, Git Sync starts the branches in the
chain's order:

1. `main` from the production stage;
2. `pre` from `main`;
3. `test` from `pre`;
4. `develop` from `test`, then the develop stage is committed.

Thus each merge request carries exactly the difference of one step.

## Promote a change

1. On a stage, click **Promote to \<next stage\>**. For example, on develop:
   **Promote to test**.
2. Git Sync opens a merge request from this stage's branch to the next
   stage's branch.
3. Review and merge it. The next stage deploys: at once in automatic mode, or
   with **Apply from Git**.
4. Repeat on the next stage: **Promote to pre**, then **Promote to
   production**.

The **Promote** card also opens a merge request between any two connected
stages. Use it for a hotfix path, for example from `pre` directly to
production, when your process allows it.

## Each environment is separate

- **Variable values.** Each stage keeps its own values. Set them for each
  stage in **Variable value**. See [Variables and secrets](07-variables-and-secrets.md).
- **Deploy policy.** Each stage managed from Git has its own policy. For
  example: test — no rules; pre — CI must pass; production — 2 approvals, CI,
  a deploy window. See [Deploy policy](08-deploy-policy.md).
- **Automatic mode.** Set it for each stage. A common choice: test and pre
  automatic, production automatic with a deploy policy.
- **Folders.** Keep the same folders on all stages of the chain.

## A hotfix in production

> **Warning.** With two-way sync off, the develop branch always gets the
> content of the develop stage. If you do not make the fix in the develop
> stage, the next promotion removes the fix from production. Before you
> merge the next promotion, read its plan comment: it must not remove or
> undo the fix.

A hotfix made with Corezoid's own **Merge** into production goes to `main` as
a commit (two-way sync). Merge `main` back into `develop` in Git, so that the
next promotion keeps it.

A hotfix in Git:

1. In your Git hosting, create a branch from `main`, fix the files, and open
   a merge request into `main`.
2. Merge it. Production deploys.
3. Merge `main` into `develop` in Git. With two-way sync, the fix comes to
   the develop stage. With two-way sync off, make the same fix in the
   **develop stage in Corezoid** and click **Commit to Git**.
4. To keep test and pre equal to production, merge `main` into `pre` and
   `test` (merge requests in your Git hosting), or let the fix arrive with the
   next promotion.

Next: [Variables and secrets →](07-variables-and-secrets.md)
