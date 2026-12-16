# 3. Connect a project

[← Contents](README.md)

You connect a project once. After that, everybody with the right to modify
the project can use Git Sync for it.

Before you start, prepare the items in [Before you start](02-before-you-start.md).

## Step 1. Open Git Sync

1. In Corezoid, open the project.
2. Open the project menu (next to the project name), or the menu of a stage
   in the list of stages.
3. Choose **Git** (with the label *beta*).

The **Git · \<project\>** window opens on top of the workspace.

- The window button **Full screen** expands it to the full browser window.
  Corezoid remembers your choice.
- To close the window, click **×**. The Esc key does not close it, so that
  you do not lose a form by mistake.
- The address in the browser changes to the Git Sync page of the project. You
  can send this link to a colleague.

If the project is not connected yet, the window shows the form
**Connect \<project\> to a repository**.

## Step 2. Create a Git connection

A **Git connection** is a Git server and the credentials for it. You create
it once and can use it for many projects.

1. Next to **Git connection**, click **New connection**.
2. Fill in the form:

| Field | What to enter |
|---|---|
| **Name** | A name for people, for example `Company GitLab`. |
| **Provider** | GitLab, GitHub, Gitea / Forgejo, or *Other Git server (no API)*. |
| **Host** | The Git server name only, for example `gitlab.example.com`. Git Sync sends the credentials only to this host. |
| **API URL** | GitLab: `https://<host>/api/v4`. GitHub: `https://api.github.com`. Gitea / Forgejo: `https://<host>/api/v1`. Empty for *Other Git server*. |
| **Username** | For HTTPS. GitLab: `oauth2`. GitHub: `x-access-token`. Gitea: the user of the token. |
| **Access token** | The token. See the rights in [Git providers](04-git-providers.md). |
| **SSH instead of HTTPS** | Optional. Click to paste an SSH **Private key** (a deploy key) and the server's **known_hosts** line instead of a token. |
| **Webhook secret** | A long random string. You enter the same value in the repository webhook in step 5. |
| **Others who can modify a project in this workspace may use this connection** | Tick to let colleagues use this connection for their projects. They cannot see the token and cannot change the connection. |

3. Click **Save connection**.

Git Sync encrypts the token, the key and the webhook secret. Nobody can read
them back, including you.

## Step 3. Connect the repository

Fill in the form **Connect \<project\> to a repository**:

| Field | Example | Notes |
|---|---|---|
| **Git connection** | `Company GitLab — gitlab.example.com (gitlab)` | The connection from step 2. |
| **Repository clone URL** | `https://gitlab.example.com/team/payments.git` | The host must be the host of the connection. For SSH: `git@gitlab.example.com:team/payments.git`. |
| **Repository path** | `team/payments` | *owner/repo*. Git Sync uses it for merge requests and webhooks. |
| **Folder in the repository** | `corezoid/payments` | Empty means the repository root. Use a folder to keep several projects in one repository. |
| **Corezoid API key** | Login `71370`, the secret | The key from [Before you start](02-before-you-start.md#why-git-sync-needs-a-corezoid-api-key). The project must be shared with it: view, create, modify, delete. |

Click **Save**. Git Sync checks that it can reach the repository and that
the API key can modify the project. If a check fails, the message says what
to fix. See [Troubleshooting](11-troubleshooting-and-faq.md).

After you save, the window shows the project page:

- the **Repository** card: the clone URL, the folder, the connection, the API
  key and the **Webhook URL**;
- a card for each stage of the project;
- the **Promote**, **Variable value** and **Activity** cards.

To change the repository settings later, click **Edit** on the Repository
card.

## Step 4. Connect the stages

Each stage card has the button **Connect to a branch**. Connect the stages
from production upwards.

### Production

1. On the production stage card, click **Connect to a branch**.
2. Fill in the **production ↔ Git** form:

| Field | Value |
|---|---|
| **Branch** | `main` |
| **Direction** | *Managed from Git — apply the branch to this stage* |
| **Automatic (on change, or on push / merge)** | Ticked (recommended): a merge deploys at once. |
| **Two-way sync** | Ticked (default): a change made in production in Corezoid goes to `main`. |
| **Check every (minutes)** | Empty: the service default (5 minutes). |
| **Folders kept in Git** | None ticked: the whole stage. Or tick the top-level folders to keep. |
| **Promotes to** | *— none —* (production is the last environment). |

3. Click **Save**.

If two-way sync is off and the stage is not read-only, the card shows: *Make
this stage read-only in Corezoid: Git can only be applied to read-only
stages.* Make it read-only in Corezoid.

### Develop

1. On the develop stage card, click **Connect to a branch**.
2. Fill in the **develop ↔ Git** form:

| Field | Value |
|---|---|
| **Branch** | `develop` |
| **Direction** | *Edited in Corezoid — commit changes to Git* |
| **Automatic** | Optional: Git Sync commits each change by itself. Leave it off to commit when you decide. |
| **Two-way sync** | Ticked (default): commits in the `develop` branch also come to the develop stage. |
| **Export even if processes contain credentials written directly (not recommended)** | Leave it off. See [Variables and secrets](07-variables-and-secrets.md#credentials-typed-into-processes). |
| **Folders kept in Git** | The same folders as on production. |
| **Promotes to** | `production` (or `test`, if you have more environments). |

3. Click **Save**.

### Folders kept in Git

The list shows the top-level folders of the stage.

- **None ticked:** Git Sync keeps the whole stage in Git.
- **Some ticked:** Git Sync keeps only these folders. It never changes or
  deletes the other folders of the stage, also during a deployment.

Tick the same folders on all connected stages of the project.

## Step 5. Add the webhook (recommended)

A webhook tells Git Sync about a push or a merge request at once. Without a
webhook, everything works, but plans and deployments start at the next
periodic check (5 minutes by default).

1. Copy the **Webhook URL** from the Repository card. It looks like
   `https://<git sync host>/api/git/v1/webhooks/<connection id>`. The card
   shows it when the connection has a webhook secret.
2. In the repository settings of your Git hosting, add a webhook with this
   URL, the **webhook secret** from step 2, and the push and merge request
   events. See the exact steps for your provider in
   [Git providers](04-git-providers.md).

## Step 6. Make the first commit

On the develop stage card, click **Commit to Git**.

The first commit does three things in this order:

1. Starts the production branch (`main`) from the current production stage.
2. Starts the develop branch from `main`.
3. Commits the develop stage to the develop branch.

Thus the first merge request shows exactly how develop differs from
production.

> A stage managed from Git, with a branch that does not exist yet, also
> shows **Start branch from stage**. This button starts the branch from the
> stage's current content. Usually you do not need it: the first commit does
> it.

## Result

| Stage | Card shows |
|---|---|
| develop | *edited in Corezoid → Git*, state *in sync*, branch `develop`, the last commit |
| production | *managed from Git → Corezoid*, state *in sync* or *pending*, branch `main` |

Next: [Git providers: tokens and webhooks →](04-git-providers.md) or
[Everyday work →](05-everyday-work.md)
