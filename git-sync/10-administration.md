# 10. Administration (self-hosted Corezoid)

[← Contents](README.md)

This page is for administrators of a self-hosted (on-premises) Corezoid. On
Corezoid Cloud, Corezoid runs Git Sync for you: contact Corezoid support ([support@corezoid.com](mailto:support@corezoid.com)) to
enable it.

## Architecture

```mermaid
flowchart LR
    B["Browser<br/>Corezoid UI"] -- "Corezoid session" --> GS["Git Sync service"]
    GS -- "public API" --> CZ["Corezoid"]
    GS --> DB[("PostgreSQL<br/>Git Sync database")]
    GS -- "HTTPS / SSH" --> GIT["Git servers<br/>GitLab, GitHub, Gitea, ..."]
    GIT -- "webhooks" --> GS
```

- Git Sync is a **separate service**. It uses only the public Corezoid API.
  Corezoid itself is not changed.
- It has **no user accounts**. It checks each user's Corezoid session and
  rights with Corezoid.
- It keeps its data in its **own small PostgreSQL database**: connections,
  links, stage settings, job history, activity.
- It needs a **master key** (32 bytes). The key encrypts Git tokens, SSH
  keys, webhook secrets and Corezoid API key secrets in the database.

## Requirements

| Item | Requirement |
|---|---|
| Corezoid | A version with process merge (`/api/2/merge`) enabled, and a web UI version with the Git Sync entry. Ask Corezoid support which versions to use. |
| PostgreSQL | Version 12 or later. One database for Git Sync. |
| Network, outbound | To Corezoid; to the Git servers and their APIs. |
| Network, inbound | Browsers and Git webhooks, through the Corezoid host. |
| Disk | A directory for working copies of repositories. It is a cache. |
| Platforms | Kubernetes (Helm) or a Linux virtual machine with systemd. Images for linux/amd64 and linux/arm64. |

## Install on Kubernetes

Ask Corezoid support for the chart and image versions. Then:

```sh
helm install gitsync oci://hub.corezoid.com/helm/gitsync --version <chart version> \
  --set corezoid.url=https://corezoid.example.com \
  --set ingress.host=corezoid.example.com \
  --set database.host=<postgres host> \
  --set database.password=<password> \
  --set masterKey.value=<master key>
```

Generate the master key once:

```sh
docker run --rm hub.corezoid.com/gitsync/gitsync:<version> -genkey
```

> **Warning.** Keep the master key in your secret store and back it up.
> Without the key, Git Sync cannot read the stored Git credentials, and users
> must enter them again.

- The ingress adds the paths `/git` and `/api/git` to the **Corezoid host**.
  This is required: the browser sends the Corezoid session cookie only to the
  Corezoid host and its subdomains.
- Alternative: a separate host under the Corezoid host, for example
  `git.corezoid.example.com`. Set `publicURL` to its address.
- No Git server? Add `--set gitea.enabled=true --set
  gitea.gitea.admin.password=<password>` to install a bundled Gitea.

## Install on a virtual machine

1. Put the `gitsync` binary into `/usr/local/bin/`. Create the system user
   `gitsync`.
2. Create a PostgreSQL database and user for Git Sync.
3. Generate the master key: `gitsync -genkey > /etc/gitsync/master.key`. Set
   the owner `gitsync` and the mode `0600`.
4. Create `/etc/gitsync/gitsync.yaml` (Corezoid URL, network settings) and
   `/etc/gitsync/gitsync.env` (database DSN; owner root, mode `0600`).
5. Install the systemd unit `gitsync.service`. Run `systemctl enable --now
   gitsync`.
6. Add the locations `/git` and `/api/git` to the Corezoid nginx server.
   Reload nginx.
7. Check: `curl -s localhost:8080/readyz` returns `ok`.

Corezoid support provides the binary, the example configuration, the
systemd unit and the nginx snippet.

## Enable Git Sync in the Corezoid interface

1. In the capi configuration, in `front_settings` → `ui`, add:

   ```erlang
   {git_sync, [{enabled, true}, {url, <<"/git/">>}]},
   ```

   For a separate host, set `url` to the full address, for example
   `<<"https://git.corezoid.example.com/git/">>`.
   With the Corezoid Helm chart, set
   `global.capi.front_setting.ui.git_sync.enabled: true`.
2. Restart capi.
3. Check: open a project as a user with the modify right. The project menu
   has **Git** with the label *beta*.

The Corezoid interface calls the Git Sync API at the address in `url`. No
other configuration is needed: Git Sync accepts browser calls from the
Corezoid host and its subdomains.

## Network access to Git servers

Users enter repository addresses. To prevent abuse, Git Sync connects only
where the network policy allows:

- only `https` and `ssh`;
- never to loopback and cloud metadata addresses;
- to private addresses only if you allow them.

For a Git server in your private network, add its host to the allowed list:

| Setting (YAML / Helm) | Environment variable | Example |
|---|---|---|
| `network.allowed_hosts` / `network.allowedHosts` | `GITSYNC_ALLOWED_HOSTS` | `gitlab.corp.local` |
| `network.allow_private` / `network.allowPrivate` | `GITSYNC_ALLOW_PRIVATE_NETWORKS` | `true` (all private addresses; not recommended) |

Git provider APIs must use `https`. Plain `http` is accepted only for hosts
in the allowed list.

## Main settings

| Setting | Environment variable | Default | Meaning |
|---|---|---|---|
| `corezoid.url` | `GITSYNC_COREZOID_URL` | — (required) | The Corezoid address. |
| `public_url` | `GITSYNC_PUBLIC_URL` | Corezoid URL + `/git` | The Git Sync address, if it has its own host. |
| `database.dsn` | `GITSYNC_DATABASE_DSN` | — (required) | The PostgreSQL connection. |
| `master_key` | `GITSYNC_MASTER_KEY`, `GITSYNC_MASTER_KEY_FILE` | — (required) | The encryption key. |
| `git.data_dir` | `GITSYNC_DATA_DIR` | `/var/lib/gitsync` | Working copies (cache). |
| `worker.default_sync_interval` | `GITSYNC_DEFAULT_SYNC_INTERVAL` | `5m` | How often automatic stages are checked. |
| `worker.concurrency` | `GITSYNC_WORKER_CONCURRENCY` | `4` | Jobs at a time in one process. |

## Operation

- **Health:** `/healthz` (the process runs), `/readyz` (the database is
  reachable).
- **Metrics:** `/metrics` (Prometheus), for example
  `gitsync_jobs_total{kind,status}`. Do not publish these paths to the
  internet.
- **Logs:** JSON on stdout. Each job also keeps its log, which users see in
  the job details.
- **Upgrades:** database migrations run at start. Roll forward only.
- **Backups:** the database and the master key. The working copies need no
  backup. Git and Corezoid keep the content.
- **Scaling:** with working copies on a shared volume, run one replica. Without
  a volume, any number of replicas can run: jobs are distributed through the
  database, one job per stage at a time.

## Security summary

- Tokens, keys and secrets are encrypted at rest. They are never logged,
  returned by the API or shown in the interface.
- Credentials of a connection are sent only to the host of that connection.
- TLS certificates and SSH host keys are always verified.
- Each user action runs with that user's Corezoid rights. Background work
  runs as the project's API key.
- Every action is in the **Activity** list (who, what, when).

Next: [Troubleshooting and FAQ →](11-troubleshooting-and-faq.md)
