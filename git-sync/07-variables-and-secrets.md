# 7. Variables and secrets

[← Contents](README.md)

Git Sync never puts secrets into Git. This page explains how variables work
across stages, and what Git Sync does when a process contains a password.

## Definitions in Git, values in Corezoid

| Part of a variable | In Git | Where it is kept |
|---|---|---|
| Short name, title, type, data type, scopes | Yes, in `variables.json` | Git |
| **Value** | **No, never** | Each stage in Corezoid |

Thus a merge request can add a new variable or change its type, but it
cannot carry a value. Each stage keeps its own values: develop can use a test
key, production the real key.

## Set a value for a stage

Use the **Variable value** card on the project page.

1. In **Stage**, select the stage (for example, *production*).
2. In **Variable short name**, enter the short name of the variable (for
   example, `bank_api_key`).
3. In **Value**, enter the value. The field hides it.
4. Click **Set value**.

Git Sync sets the value in the stage with **your** Corezoid rights. A
read-only stage is unlocked for the change and locked again. To set a value
on a stage managed from Git, you need the right to unlock that stage in
Corezoid.

The **Activity** list records who set which variable on which stage, but
never the value.

## A new variable that production does not have yet

When a merge request adds a new variable, production does not have it yet.
Set its production value **before** the deployment:

1. Set the value as above: stage *production*, the new short name, the
   value.
2. Git Sync answers that it keeps the value until a deployment creates the
   variable. It stores the value encrypted.
3. Merge the merge request. The deployment creates the variable with this
   value.

If you skip step 1, the deployment stops before it changes anything. The
stage shows *pending* with the list of variables that need a value. Set the
values, then click **Apply from Git** (or wait for the next check in
automatic mode).

## Credentials typed into processes

A process must not contain a password, a token or a key typed directly
into a node. Use a secret variable of the stage instead:

```
{{env_var[@bank_api_key]}}
```

Before each commit, Git Sync scans the stage. It looks for:

- fields that always hold a credential: `password`, `api_secret`,
  `api_secret_outer`, `client_secret`, `private_key`, `access_token`,
  `refresh_token`, `api_key`, `token`, `Authorization`, and similar;
- well-known credential formats anywhere: private keys, `Bearer` and `Basic`
  values, GitHub, GitLab, AWS, Slack and Stripe keys, a password in a URL
  (`https://user:password@host`).

A field with a reference (`{{env_var[...]}}` or another `{{…}}` expression) is
not a finding.

If Git Sync finds a credential, it **refuses to commit**. The job details
show each place: the process, the node and the field, and why. They never
show the value. Example:

```
Credentials are written directly into these places. Move each into a secret
variable of the stage and use {{env_var[@name]}} instead:
− process /payments/Issue card, node "call bank" — headers.Authorization: Authorization header
```

To fix it:

1. In the develop stage, create a secret variable (for example,
   `bank_api_key`) with the value.
2. In the node, replace the value with `{{env_var[@bank_api_key]}}`.
3. Deploy the process and click **Commit to Git** again.
4. Set the variable's value on each other stage (see above).

### If the finding is wrong

If a field only looks like a credential, you can let the stage commit
anyway: **Settings** → tick **Export even if processes contain credentials
written directly (not recommended)**. Use it only after you checked every
finding. The **Activity** list records the change.

> **Warning.** With this setting on, real credentials can reach Git. Anyone
> with read access to the repository can then read them. If a real secret
> reached Git, replace the secret at its source. Removing it from Git is not
> enough.

## Good practice

- Keep every secret in a secret variable. Never type it into a node.
- Use the same variable short names on all stages. Only the values differ.
- Prefer aliases and variables over hard-coded process ids and hosts. Then
  the same files work on every stage.

Next: [Deploy policy →](08-deploy-policy.md)
