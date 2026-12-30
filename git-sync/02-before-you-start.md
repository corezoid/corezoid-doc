# 2. Before you start

[← Contents](README.md)

Prepare these items before you connect a project. It takes about 10 minutes.

## Checklist

| # | Item | Details |
|---|---|---|
| 1 | **Git Sync is enabled** on your Corezoid | Open a project and open its menu. If the menu has the item **Git** with the label *beta*, Git Sync is enabled. If not: on Corezoid Cloud, contact Corezoid support ([support@corezoid.com](mailto:support@corezoid.com)); on a self-hosted Corezoid, ask your administrator ([Administration](10-administration.md)). |
| 2 | The right to **modify** the project | Git Sync asks Corezoid who you are and what you may do. Without the modify right, the **Git** item is not shown. |
| 3 | A project with at least **two stages** | Usually `develop` and `production`. You can add `test` and `pre` ([Environments](06-environments.md)). |
| 4 | The production stage is **read-only** | In Corezoid, make the stage immutable (read-only). Git Sync applies branches only to read-only stages. |
| 5 | A **Git repository** | An empty repository is fine. One repository can hold several projects in different folders. |
| 6 | A **Git access token** (or an SSH deploy key) | See the token rights for your provider in [Git providers](04-git-providers.md). |
| 7 | A **Corezoid API key** in the same workspace | Background work runs as this key. See below. |

## Why Git Sync needs a Corezoid API key

Some work happens when nobody has the project open:

- an automatic commit after a change in the develop stage;
- a deployment after a merge in Git;
- the periodic check of each stage.

Git Sync does this work as a Corezoid **API key** that you choose. Actions
that you start yourself run with your own Corezoid rights.

To prepare the API key:

1. In the workspace, open **Users & Groups** and create an **API key** (for
   example, `git-sync-payments`).
2. Copy its **login** and **secret**. Corezoid shows the secret only once.
3. Share the project with the API key. Give all four rights: **view,
   create, modify, delete**.

> **Tip.** Use a separate API key for each project, or for each team. You can
> then revoke one key without an effect on other projects.

## Why production must be read-only

A stage managed from Git must change only from Git. If it is read-only in
Corezoid, nobody can edit it by mistake in the editor. Git Sync unlocks the
stage for the time of a deployment and locks it again.

With two-way sync on (turn it on in the production stage's settings), a
change made in production in Corezoid, for example with **Merge** from
develop, goes to the production branch as a commit. With two-way sync off
(the default), Git Sync shows the state **drift** instead.
See [Everyday work](05-everyday-work.md#two-way-sync).

## Recommended Git settings

- **Protect the production branch** (`main`) in your Git hosting. Allow
  changes only through a merge request with at least one approval.
- **Do not delete the source branch on merge.** The `develop` branch must
  stay after each merge. On GitHub, turn off *Automatically delete head
  branches* in the repository settings.
- **Use a token for this repository only**, not a personal token with access
  to everything.
- **Two-way sync needs push rights.** Git Sync commits changes made in
  Corezoid directly to the stage's branch. If the token cannot push to a
  protected branch, the sync of that stage fails with a clear message. Then
  let the token push to the branch, or turn two-way sync off for the stage.

Next: [Connect a project →](03-connect-a-project.md)
