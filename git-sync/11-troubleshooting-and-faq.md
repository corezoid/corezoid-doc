# 11. Troubleshooting and FAQ

[← Contents](README.md)

## Messages and what to do

### Opening Git Sync

| Message or symptom | What to do |
|---|---|
| The menu has no **Git** item | Git Sync is not enabled on your Corezoid, or you do not have the right to modify the project. On Corezoid Cloud, contact support ([support@corezoid.com](mailto:support@corezoid.com)). On a self-hosted Corezoid, ask the administrator ([Administration](10-administration.md#enable-git-sync-in-the-corezoid-interface)). |
| *Your Corezoid session is not accepted by Git Sync. Sign in again and reload the page.* | Your Corezoid session expired. Sign in again. |
| *You need the right to modify this project to work with Git.* | Ask the project owner to give you the modify right. |
| *Git Sync is not available right now.* | The Git Sync service does not answer. Try again in a few minutes. If it continues, contact support or the administrator. |

### Connecting

| Message | What to do |
|---|---|
| *the Corezoid API key … cannot modify this project; share the project with it (view, create, modify, delete)* | Share the project with the API key with all four rights. |
| *cannot reach the repository: …* | Check the clone URL. Check that the token has access to this repository. |
| *the repository must be on "…", the host of the connection* | The clone URL has another host than the connection. Use a connection for that host. |
| *destination not allowed by the network policy: … resolves to the private address …* | The Git server is in a private network. Ask the administrator to allow it ([Administration](10-administration.md#network-access-to-git-servers)). |
| *enter the token again: the host, provider, API URL or username changed* | For safety, Git Sync does not reuse a token for another destination. Enter the token again. |
| *Make this stage read-only in Corezoid: Git can only be applied to read-only stages.* | Make the stage immutable in Corezoid. |

### Committing

| Message | What to do |
|---|---|
| *Credentials are written directly into these places…* | Move each value into a secret variable ([Variables and secrets](07-variables-and-secrets.md#credentials-typed-into-processes)). |
| *no changes* | The stage and the branch already match. Did you deploy the process in Corezoid? Git Sync commits the deployed version. |
| *branch … already exists; this stage is managed from Git, so changes come from the branch* | You clicked **Start branch from stage** on a stage whose branch exists. Nothing to do. |

### Deploying

| Message or symptom | What to do |
|---|---|
| *variable(s) … are new to stage …; set their value first* | Set the value on that stage in **Variable value**. Then click **Apply from Git**. |
| *commit … waits: needs N approval(s); merge request … has M* | The deploy policy waits for approvals of the final version. Get the approvals. Git Sync deploys at the next check. |
| *commit … waits: CI of the commit has not finished yet* | Wait for the CI. |
| *CI of the commit failed* | Fix the CI, push a new commit. |
| The deployment waits outside a deploy window | It deploys when the window opens. |
| State **error**, message from Corezoid (for example *merge failed: …*) | Corezoid rejected the commit. Nothing was applied. Fix it with a new commit or a revert. Git Sync does not apply the same commit again. |
| State **drift** | Two-way sync is off and somebody changed the stage by hand. Click **Apply from Git**, or make the change in develop and promote it. |
| State **conflict** | The same object changed in Corezoid and in Git. Click **Keep Corezoid version** or **Keep Git version**. |
| *cannot push the changes made in Corezoid to …* | The branch is protected against pushes by the token. Let the token push to the branch, or turn two-way sync off for the stage. |
| *… has changes in Corezoid that are not deployed yet* | Commits from Git wait. Deploy or discard the changes in the stage. |
| A Merge in Corezoid did not reach Git | Drafts are not exported: deploy first. On a stage in manual mode, Git Sync commits only changes reported by the Corezoid page; click **Sync**. |
| A restore fails: the push is rejected | The branch is protected against direct pushes by the token. Revert the merge in your Git hosting instead. |

### Merge requests and webhooks

| Symptom | What to do |
|---|---|
| The merge request has no plan comment | The webhook is missing, or its secret differs from the connection's webhook secret. Check the webhook deliveries in your Git hosting. Without a webhook, the plan comes with the next periodic check. |
| The webhook delivery returns 401 | The webhook secret differs. Enter the same secret in the webhook and in the connection. |
| *both stages must be connected to branches* | Connect the source and the target stages before you open a pull request. |
| Open pull request fails: a merge request already exists | Only one merge request between two branches can be open. Use the open one. New commits go into it. |
| GitHub deleted the `develop` branch after a merge | Turn off *Automatically delete head branches* in the repository settings. Click **Commit to Git** on develop to start the branch again. |

## FAQ

**Does Git Sync change Corezoid itself?**
No. It is a separate service. It uses only the public Corezoid API, like
any integration.

**Who can use Git Sync for a project?**
Every user with the right to modify the project. Settings that affect a
read-only stage (its branch, folders, policy, variable values, restore) need
the right to unlock that stage in Corezoid.

**Are passwords stored in Git?**
No. Variable values never go to Git. Git Sync refuses to commit a process
with a credential typed into a node.

**Can I keep only part of a project in Git?**
Yes. When you connect a stage, tick the folders to keep. Git Sync does not
touch the other folders.

**Can several projects use one repository?**
Yes. Give each project its own **Folder in the repository**.

**What if two people change the same process?**
Between branches: changes made in Corezoid go to the develop branch, and a
hotfix in Git goes to `main`. If they touch the same lines, the merge request
shows a normal Git conflict. Resolve it in Git.
Inside one stage (two-way sync): if the same object changed in Corezoid and
in the stage's branch, the stage shows **conflict**. Keep one version.

**Is a failed deployment dangerous?**
No. Corezoid applies a deployment as a whole. If Corezoid rejects a change,
nothing is applied. The reason is in the job and in the merge request.

**Where are the backups?**
In the project's versions in Corezoid. Git Sync saves one before each
deployment and keeps the last three. The best rollback is **Restore…**,
because it also keeps Git and the stage in step.

**Can I edit the files in Git by hand?**
Yes. Keep the `uuid`s, and keep references valid. See
[What Git Sync writes to Git](09-repository-format.md#edit-files-by-hand).

**Does Git Sync work with Bitbucket or Azure DevOps?**
Yes, as *Other Git server*: commits, branches and deployments work, but
without merge request integration and webhooks. Full support is planned.

**Can I stop using Git Sync?**
Yes. Disconnect the stages (**Settings → Disconnect**). The project stays as
it is in Corezoid. The repository keeps its history. Remember to make the
production stage editable again if you need it.

**What does "beta" mean for my data?**
Git Sync never deletes your Git history and always saves a backup before a
deployment. The beta label means that some settings are not in the
interface yet ([Beta scope](README.md#beta-scope)), and that details of the
interface can change. Send feedback to Corezoid support.

[← Contents](README.md)
