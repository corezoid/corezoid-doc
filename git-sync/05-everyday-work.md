# 5. Everyday work

[← Contents](README.md)

Open Git Sync from the project menu or the stage menu: **Git**. The project
page shows a card for each stage, the **Promote** card, the **Variable
value** card and the **Activity** card.

## Quick reference

| You want to | Do this |
|---|---|
| Save your work to Git | Deploy the process in Corezoid as usual. Then click **Commit to Git** on the develop stage, or let automatic mode do it. |
| Promote to production | In the **Promote** card, select *From* and *To*, then click **Open pull request**. Or click **Promote to …** on the stage. |
| Review | Open the merge request in your Git hosting. Read the diff and the plan comment. |
| Deploy | Merge the merge request. Automatic stages deploy by themselves. In manual mode, click **Apply from Git**. |
| See what a deployment would change | Click **Plan** on the stage. Nothing is changed. |
| Look for differences | Click **Check**. It reports changes not in Git, commits not applied, or drift. |
| Bring Corezoid and Git together | Click **Sync** (two-way stages). See [Two-way sync](#two-way-sync). |
| Keep one version after a conflict | Click **Keep Corezoid version** or **Keep Git version** on the stage. |
| Roll back | Click **Restore…** next to an earlier deployment in the jobs table. Or revert the merge in Git. |
| Set a secret for a stage | Use the **Variable value** card. |
| See who did what | Click **Show** in the **Activity** card. |

## The stage card

Each connected stage has a card:

```
production  #201878  read-only  managed from Git → Corezoid  in sync      [Plan] [Apply from Git] [Check] [Settings]
Branch main · Last commit 2f78c1a9e0 · Synced 15.12.2026 10:20 · automatic · Policy: 1 approval(s) of the merge request, green CI
┌──────────────┬───────────┬──────────┬──────────────────┬─────────────────────────────────────┐
│ Job          │ Status    │ By       │ Started          │ Result                              │
├──────────────┼───────────┼──────────┼──────────────────┼─────────────────────────────────────┤
│ check #412   │ succeeded │ automatic│ 15.12.2026 10:20 │ applied 2f78c1a9e0, 2 change(s)     │
│ apply #398   │ succeeded │ Ann Lee  │ 12.12.2026 16:05 │ applied 9be04d11c2, 5 change(s) [Restore…] │
└──────────────┴───────────┴──────────┴──────────────────┴─────────────────────────────────────┘
```

| Element | Meaning |
|---|---|
| `#201878` | The stage id in Corezoid. |
| *read-only* | The stage is immutable in Corezoid. |
| *edited in Corezoid → Git* / *managed from Git → Corezoid* | The direction. With two-way sync, the arrow is *⇄*. |
| State | *in sync*, *pending*, *conflict*, *drift* or *error*. See [States](#states). |
| Branch, Last commit | The branch and the last commit that Git Sync committed or applied. |
| Synced | When Git Sync last brought the stage and the branch together. |
| *automatic* / *manual* | The mode. *automatic, every 10 min* shows a custom check interval. |
| *N folder(s) only* | The stage keeps only some folders in Git. |
| *Policy: …* | The deploy policy of the stage. See [Deploy policy](08-deploy-policy.md). |

### Buttons

| Button | Shown on | What it does |
|---|---|---|
| **Sync** | Two-way stages, after the first commit | Commits the changes made in Corezoid, then applies the commits made in Git. Replaces **Commit to Git** and **Apply from Git**. |
| **Keep Corezoid version** / **Keep Git version** | A stage in state *conflict* | Keeps one version of each object changed in both places. Asks for confirmation. |
| **Commit to Git** | Edited in Corezoid | Commits the stage to its branch. |
| **Plan** | Managed from Git | Shows what **Apply from Git** would change. Changes nothing. |
| **Apply from Git** | Managed from Git | Makes the stage match its branch. Asks for confirmation. |
| **Start branch from stage** | Managed from Git, while its branch does not exist | Creates the branch from the stage's content. |
| **Promote to \<stage\>** | A stage with a next environment | Opens a merge request into the next environment's branch. |
| **Check** | All | Looks for differences. In automatic mode, also acts: commits or applies. |
| **Settings** | All | Opens the stage settings: branch, direction, automatic mode, folders, next environment, disconnect. |
| **Connect to a branch** | A stage that is not connected | Connects the stage. See [Connect a project](03-connect-a-project.md#step-4-connect-the-stages). |

### Jobs

Each action is a **job**. The table shows the last jobs of the stage:

| Column | Meaning |
|---|---|
| Job | The kind and the number: `export` (commit), `plan`, `apply`, `check`, `restore`, `sync`. |
| Status | `queued`, `running`, `succeeded`, `failed`. |
| By | The person who started the job, or *automatic*. |
| Started | Date and time. |
| Result | A short result, for example *committed 2f78c1a9e0, 3 change(s)*, *nothing to apply*, *stage matches Git*, or the error. |

A stage runs one job at a time. If you click a button while a job runs,
Git Sync shows the running job.

Click a row to open the **job details**:

- the changes: `+` added, `~` changed, `−` removed objects;
- warnings;
- credentials found in processes (see [Variables and secrets](07-variables-and-secrets.md#credentials-typed-into-processes));
- *Backup saved as Corezoid project version #N*;
- the error, if the job failed;
- the full log.

The page updates by itself while a job runs.

## Commit your work

1. Edit and deploy processes in the develop stage, as before.
2. In Git Sync, click **Commit to Git** on the develop stage.

The commit:

- has you as its **author** (your Corezoid name);
- has a message that lists the changed objects;
- contains only real changes. If nothing changed, the result is *no changes*.

If a process has a password or a token typed into a node, Git Sync refuses to
commit. The job shows where it is. See
[Variables and secrets](07-variables-and-secrets.md#credentials-typed-into-processes).

## Open a merge request

1. In the **Promote** card, select **From** (for example *develop
   (develop)*) and **To** (for example *production (main)*).
2. Click **Open pull request**.

Git Sync opens a merge request from the develop branch to the production
branch and shows its number. Only one merge request between two branches can
be open. While it is open, new commits to the develop branch go into it, so
you do not need a new one.

With a webhook, Git Sync adds a **plan comment** to the merge request within
seconds:

```markdown
**Corezoid — production** (`9be04d11c2a4`) would change:

Added:
- process /payments/Refund

Changed:
- process /payments/Issue card
- variable fee_percent

Corezoid operations: 3. They are applied when this is merged into `main`.

Deploy policy of production: 1 approval(s) of the merge request, green CI.
```

It also sets the commit status `corezoid/production`. Each new push to the
merge request updates the plan.

> With *Other Git server*, there is no **Open pull request**. Open the merge
> request in your Git hosting. Use **Plan** to see the changes.

## Review

The merge request has one file for each process, folder, dashboard, the
aliases and the variable definitions. Files are readable JSON with sorted
keys, so the diff shows only real changes. See
[What Git Sync writes to Git](09-repository-format.md).

Check:

- the plan comment: which objects production will get, change or lose;
- the diff of each changed process;
- the commit status `corezoid/<stage>`.

## Deploy

Merge the merge request.

- **Automatic stage:** Git Sync applies the branch at once (with a webhook)
  or at the next check (without a webhook).
- **Manual stage:** click **Apply from Git** on the stage, then **Apply** in
  the confirmation.

> **Warning.** **Apply from Git** makes the stage match the branch. Objects
> in the kept folders that are not in Git are **removed** from the stage. Git
> Sync saves a backup version first.

During the deployment, Git Sync:

1. checks the deploy policy, if the stage has one;
2. checks that every new variable has a value for this stage;
3. saves a backup version of the stage in the project's versions in
   Corezoid (the last three are kept);
4. applies all changes as one operation;
5. sets the commit status and adds the result to the merge request.

If the policy is not met, the stage shows *pending* with the reason, and the
deployment waits. See [Deploy policy](08-deploy-policy.md).

## Plan and Check

- **Plan** shows what **Apply from Git** would do now. The result is *N
  change(s) pending* or *stage matches Git*. Open the job to see the list.
- **Check** compares the stage and its branch:
  - on a develop stage: changes in Corezoid that are not in Git;
  - on a stage managed from Git: new commits that are not applied, and
    changes made by hand (*drift*).

  In automatic mode, **Check** also commits or applies.

## Two-way sync

Two-way sync is on by default for each connected stage. Turn it off in the
stage's **Settings** (**Two-way sync**).

### Changes made in Corezoid go to Git

Each change made in Corezoid and deployed goes to the stage's branch as a
commit:

- an edit in the editor, after deploy;
- Corezoid's own **Merge** of one stage into another, for example develop
  into production;
- an import into the stage.

The Corezoid page tells Git Sync about the change at once. The commit has you
as its author, and its title ends with *made in Corezoid*. If Git Sync finds
the change only at a periodic check, the commit says *periodic check (author
not known)*.

On a stage in manual mode, Git Sync commits a change that you made in the
Corezoid page. It does not apply commits from Git by itself: click **Sync**.

> **Note.** Drafts are not exported. Deploy a change first.

### Commits in Git come to the stage

A commit in the stage's branch comes to the stage at the next check
(automatic mode) or when you click **Sync**.

An editable stage, such as develop, gets commits from Git only when the
owner of the project or of the stage clicks **Sync**. Git Sync makes the
stage read-only for the time of the update, because Corezoid updates only
read-only stages. Then it makes the stage editable again with the owner's
rights: Corezoid lets only the owner do this. Until the owner clicks
**Sync**, the stage shows *pending*.

If the stage has changes that are not deployed, Git Sync waits. The stage
shows *pending*. Deploy or discard the changes.

The deploy policy of a production stage still applies to commits from Git.

### Conflicts

Git Sync compares each object (process, folder, alias, variable) with its
version at the last sync. If an object changed only in one place, Git Sync
takes that change. If a process changed in both places but in different
nodes, Git Sync takes both changes.

If the same object changed in both places in a different way, the stage gets
the state **conflict**. The detail line lists the objects, for example:
*process /payments/fee: changed in Corezoid, removed in Git*. Nothing is
changed until you choose:

1. Click **Keep Corezoid version** or **Keep Git version**.
2. Confirm.

Git Sync keeps that version of each object in conflict, and takes all other
changes from both places. On a stage managed from Git, only users who may
unlock the stage in Corezoid can choose.

## Roll back a deployment

### With Restore (recommended)

1. On the stage managed from Git, find an earlier successful deployment in
   the jobs table. It has the button **Restore…**.
2. Click **Restore…**. Git Sync runs a plan: what going back to that version
   would change. The job details open.
3. Read the changes. Click **Restore this version**, then **Restore** in the
   confirmation.

Git Sync then:

1. adds a new commit to the branch with the content of that version (*Corezoid
   \<stage\>: restore to \<commit\>*). The history is kept;
2. saves a backup version of the stage;
3. applies the commit.

Rules:

- You can restore only a version that this stage ran before.
- You must have the right to unlock the read-only stage in Corezoid.
- Approvals, CI and deploy windows do not hold a restore. It is the emergency
  way back. The list of deployers applies.
- If the branch is protected against direct pushes by the token, the restore
  fails. Use a revert instead.

### With a revert in Git

1. In your Git hosting, revert the merge: GitLab — **Revert** on the merge
   request; GitHub — **Revert** on the pull request; or `git revert -m 1
   <merge commit>`.
2. Merge the revert merge request.

The revert deploys like any other merge.

### From a backup version

Each deployment saved a backup in the project's versions in Corezoid. Use it
only if Git Sync is not available. After that, the stage shows *drift*.

## States

| State | Meaning | What to do |
|---|---|---|
| **in sync** | The stage and its branch match. | Nothing. |
| **pending** | Something waits. The detail line says what: changes not committed, commits not applied, a new variable needs a value, or a commit waits for the deploy policy. | Follow the detail line. |
| **conflict** | Two-way sync: an object changed both in Corezoid and in Git. | Click **Keep Corezoid version** or **Keep Git version**. See [Conflicts](#conflicts). |
| **drift** | Two-way sync is off, and somebody changed a stage managed from Git in Corezoid after the last deployment. | Click **Apply from Git** to restore the stage from Git. Or make the same change in develop and promote it. |
| **error** | The last job failed. The detail line and the job say why. | Fix the cause. A commit that Corezoid rejected is not applied again: fix it with a new commit or a revert. |

## Activity

Click **Show** in the **Activity** card. The list shows the last 100 actions
in the project, with the person and the time: connections, stage settings,
jobs started, variable values set (without the values), restores.

## Stage settings and disconnect

Click **Settings** on a stage to change its branch, direction, two-way sync,
automatic mode, check interval, folders or next environment. Click **Save**.

To stop keeping a stage in Git, click **Settings → Disconnect**. Nothing is
deleted in Corezoid or in Git.

> Changing or disconnecting a stage managed from Git needs the right to
> unlock that stage in Corezoid. These settings decide what reaches
> production.

Next: [Environments →](06-environments.md)
