# Contributing

How to check the playbook, and how to change a role or add a new one.

## ✅ Validating

```sh
python3 scripts/check.py                    # exits 0 when the playbook is valid
python3 -m unittest discover -s tests       # tests for the validator
```

`check.py` (Python 3.10+, standard library only) checks `team.json` and every model set against their format; that every bundle path is canonical, exists inside `roles/<role>/` or `shared/` and passes through no symbolic link; that every role folder sits in `roles/` and is declared; that no Markdown file there or in `shared/` is unbundled; every `ROLE.md` against the [`ROLE.md` contract](role-contract.md); and that no text uses the launcher-specific words in `FORBIDDEN`. It guards this repository against accidental damage; it is not a general Markdown linter, and reviewers still read the text. CI (`.github/workflows/check.yml`) runs both commands on every pull request and on pushes to `main`.

## 🛠️ Changing or adding a role

To change a role, edit its `roles/<role>/ROLE.md` or skills and run `python3 scripts/check.py`. Keep the required headings. Write for an agent that knows nothing else: imperative, specific, each non-obvious rule with a one-line reason.

To add a skill, create `roles/<role>/skills/<name>.md` (or `shared/<name>.md`) and add it to the bundle of every role that needs it in `team.json`. An unbundled Markdown file fails the check as an orphan, and so does every Markdown file of a role folder that is not in `team.json`.

To add a role:

1. Create `roles/<role>/ROLE.md` with the seven required headings; the title is the role name (`# Release Manager` for `release-manager`).
2. Unless it is the lead, include the common worker rules (copy them from an existing worker role), with the agent-ban line, and put the first-line instruction and the stamp line `ROLE: <role>` in the `## Report` section.
3. Add the role to `team.json` with its stamp, instances and bundle (always including `shared/reporting.md` and `shared/verification.md`).
4. Add a model for it to every file in `models/`.
5. Update the approved-team assertions in `tests/` (the repository test pins the six roles).
6. Run the validator and the tests.
