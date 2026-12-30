# Corezoid Git Sync (beta)

> **Beta: Corezoid → Git only.** In the beta Git keeps the history of your
> stages and never changes them. Production gets changes through
> Corezoid's own **Merge** from a Git branch or tag. Deploy from Git is not
> in the beta. See [Beta scope](#beta-scope). Send feedback and questions to Corezoid support ([support@corezoid.com](mailto:support@corezoid.com)).

Git Sync keeps your Corezoid projects in Git and deploys them from Git.

- Every change to a process has an author, a date and a readable diff.
- Changes reach production through a reviewed merge request (pull request).
- Production is updated when the merge request is merged.
- A rollback is one click, or a `git revert`.

Git Sync works with **GitLab**, **GitHub** and **Gitea / Forgejo**, and with
any other Git server in a reduced mode. It is built into the Corezoid
interface: open a project and choose **Git** in its menu.

## The idea in one picture

```mermaid
flowchart LR
    subgraph Corezoid
        DEV["develop stage<br/>(you edit here)"]
        PROD["production stage<br/>(read-only)"]
    end
    subgraph Git
        BD["branch develop"]
        BM["branch main"]
    end
    DEV -- "Commit to Git" --> BD
    BD -- "merge request:<br/>plan, review, approval" --> BM
    BM -- "applied on merge" --> PROD
```

1. You edit processes in the Corezoid editor, on the **develop** stage, as
   before.
2. **Commit to Git** saves the stage to the `develop` branch.
3. **Open pull request** opens a merge request from `develop` to `main`.
   Git Sync adds the **plan** to it: the exact list of changes for
   production.
4. A reviewer merges the merge request. Git Sync applies `main` to the
   **production** stage within seconds and saves a backup first.

Production stays **read-only** in Corezoid. Only Git changes it.

## Contents

| # | Page | For |
|---|---|---|
| 1 | [How Git Sync works](01-how-it-works.md) | Everyone |
| 2 | [Before you start](02-before-you-start.md) | The person who connects a project |
| 3 | [Connect a project](03-connect-a-project.md) | The person who connects a project |
| 4 | [Git providers: tokens and webhooks](04-git-providers.md) | The person who connects a project |
| 5 | [Everyday work](05-everyday-work.md) | Developers, reviewers, release managers |
| 6 | [Environments: develop → test → pre → production](06-environments.md) | Release managers |
| 7 | [Variables and secrets](07-variables-and-secrets.md) | Developers, release managers |
| 8 | [Deploy policy](08-deploy-policy.md) | Release managers, security officers |
| 9 | [What Git Sync writes to Git](09-repository-format.md) | Reviewers, anyone who edits files in Git |
| 10 | [Administration (self-hosted Corezoid)](10-administration.md) | Administrators |
| 11 | [Troubleshooting and FAQ](11-troubleshooting-and-faq.md) | Everyone |

## Key facts

- **No new accounts.** Git Sync uses your Corezoid session and your Corezoid
  rights. To work with a project in Git Sync, you need the right to
  **modify** that project.
- **Your Corezoid is not changed.** Git Sync is a separate service. It uses
  only the public Corezoid API.
- **No secrets in Git.** Variable values never go to Git. Git Sync refuses to
  commit a process that has a password or a token typed into a node.
- **Part of a project is fine.** You can keep only some folders of a stage in
  Git. Git Sync does not touch the other folders.
- **You can stop at any time.** Disconnect the stages. The project stays as
  it is in Corezoid, and the repository keeps its history.

## Beta scope

In the beta Git Sync works in one direction: Corezoid → Git.

Available:

- connect a project to a repository, create a Git connection;
- connect stages to branches: automatic mode, check interval, folders;
- **Commit to Git**, **Check**, **Start branch from stage**;
- **Merge from Git**: in Corezoid's own **Compare** and **Merge**, choose a
  branch or a tag as the source. Review the difference and merge as usual.
  A variable the stage does not have is created with an empty value. Set
  its value in the stage;
- **version tags**: when you save a version of a stage, its commit gets a
  tag `v1.0.0` (or `<folder>/v1.0.0`) with the version's changelog.
  Deleting the version for good deletes the tag;
- projects kept in Git are marked in Corezoid;
- jobs with details: changes, warnings, found credentials, log;
- **Activity** of a project and of each stage: who did what and when.

Not in the beta (described in this guide for the next releases):

- stages managed from Git: **Plan**, **Apply from Git**, **Restore…**,
  drift, deploy on merge, plan comments on merge requests;
- two-way sync and conflicts;
- **Promote to …**, environment chains, [Deploy policy](08-deploy-policy.md).

A stage saved earlier as "managed from Git" works as "edited in Corezoid".

Also not yet in the Corezoid interface:

- **Edit or delete a Git connection**, and **disconnect the repository** from
  a project. To do this, contact support or your administrator.
- **Bitbucket** and **Azure DevOps**: they work as *Other Git server* (no
  merge request integration). Full support is planned.

## Support

Questions, problems and feedback on the beta: [support@corezoid.com](mailto:support@corezoid.com).
Include the workspace, the project id and, for a failed job, its number.
