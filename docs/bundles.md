# 📦 How a bundle is assembled

How `team.json` turns the files of this repository into one instruction file per agent, and what a launcher should rely on.

A **lead** talks to the human owner, clarifies the task, writes a spec and a plan, and dispatches **workers**. Each worker runs alone in its own isolated workspace, with no shared memory and no view of the others. This repository holds the instructions each of them reads. It is plain Markdown and JSON with no tie to any particular launcher: any tool can assemble one instruction file per role from it.

`team.json` lists, per role, the ordered files of its **bundle**:

```json
"executor": {
  "stamp": "ROLE: executor",
  "instances": 1,
  "bundle": [
    "roles/executor/ROLE.md",
    "roles/executor/skills/following-plan.md",
    "roles/executor/skills/tests-first.md",
    "roles/executor/skills/handling-review.md",
    "shared/verification.md",
    "shared/debugging.md",
    "shared/severity.md",
    "shared/reporting.md"
  ]
}
```

A bundle always starts with the role's `roles/<role>/ROLE.md`, then the role's own skills, then the shared files it needs. The instruction file for a role is these files concatenated in that order. A launcher loads it into the agent's context before the agent does anything. `instances: 2` means up to two agents with the same instructions can run independently. For the reviewer, the second instance is used only in the money-or-secrets class (the spec's project class is "handles money or secrets"); otherwise one reviewer reviews each pull request.

To see exactly what an agent receives:

```sh
python3 scripts/check.py --print executor > executor.md   # word count on stderr
```

Each file in the output is preceded by an HTML comment naming it, e.g. `<!-- file: roles/executor/ROLE.md -->`.

**For launchers and other consumers.** Read the bundle paths from `team.json` rather than hard-coding them. Role files live in `roles/<role>/`, so every role bundle path has the form `roles/<role>/...`; the cross-references inside the role texts and the `--print` file markers use the same paths. Shared files live in `shared/`, model sets in `models/`, and `team.json` uses format schema 1.
