# 9. What Git Sync writes to Git

[← Contents](README.md)

This page describes the files in the repository. Read it if you review merge
requests or edit files in Git by hand.

## Layout

```
<folder in the repository>/
  .corezoid/
    format.json                 {"corezoid_git_format": 1}
    scope.json                  only when the stage keeps some folders
  aliases.json                  all aliases, sorted by short name
  variables.json                variable definitions, sorted by short name, no values
  processes/
    <Process title>.process.json
    <Folder title>/
      _folder.json
      <Process title>.process.json
      <Dashboard title>.object.json
      <Subfolder title>/...
```

- One project is one folder. Several projects can share one repository.
- The tree follows the folders of the stage. File names come from titles.
  Characters that are not safe for file systems become `_`. Titles that
  clash get a suffix `~<uuid prefix>`.

## Identity is the uuid, not the file name

Each file has the `uuid` of its object. Git Sync finds objects by `uuid`,
never by the file name.

- A rename or a move in Corezoid is a rename in Git. The diff shows it as a
  rename.
- The stage's own id is not stored. If two stages have the same content,
  their branches have identical files.

## Canonical JSON

Git Sync writes every file in one way: keys sorted, two-space indentation,
a newline at the end. The same content always gives the same bytes. Thus a
commit has only real changes, and a diff is short.

## No installation-specific numbers

Corezoid ids differ between stages and installations. Git Sync replaces them
with stable references:

| In Corezoid | In Git |
|---|---|
| A process id (`conv_id`, alias target) | `"conv:<process uuid>"` |
| `conv[<id>]` inside a string | `conv[conv:<process uuid>]` |
| A node id (`to_node_id`, `err_node_id`, and in strings) | `"node:<node uuid>"` |
| The stage's own id | `"stage:self"` |
| The project's own id | `"project:self"` |
| Internal ids (`obj_id`, `parent_id`, node `id`, `user_id`) | removed |

References to objects outside the project stay as they are. During a
deployment, Corezoid translates the references to the ids of the target
stage.

## Objects

| File | Contains |
|---|---|
| `*.process.json` | A process or a state diagram (`conv_type`), with its nodes sorted by uuid. Code nodes contain their source code. |
| `_folder.json` | The folder: `uuid`, `title`, `description`. |
| `*.object.json` | Other stage objects, for example dashboards. |
| `aliases.json` | For each alias: `short_name`, `title`, `obj_to_type`, `obj_to_id` (a reference), `uuid`. |
| `variables.json` | For each variable: `short_name`, `title`, `env_var_type`, `data_type`, `scopes`, `uuid`. **Never** the value. |

## Edit files by hand

You can edit files in Git, for example for a hotfix or to resolve a
conflict. Follow these rules:

- Keep each `uuid`. A new object needs a new uuid (any UUID v4).
- References must resolve. A `node:` reference must point to a node of the
  same process. A `conv:` reference must point to a process in the tree, or
  to a process outside the project as a plain id.
- File names do not matter. Git Sync renames files at the next commit.

Before Git Sync contacts Corezoid, it checks the references. If a reference
is broken, the job names it, and nothing is applied.

> **Tip.** Click **Plan** on the target stage before you merge a hand edit.
> The plan shows how Corezoid will read your change.

Next: [Administration →](10-administration.md)
