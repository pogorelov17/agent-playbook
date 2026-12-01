<h1 align="center">📘 Agent Playbook</h1>

<p align="center"><b>Roles, skills, and model sets for a team of coding agents.</b></p>

<p align="center">
  <a href="https://github.com/pogorelov17/agent-playbook/actions/workflows/check.yml"><img alt="CI" src="https://github.com/pogorelov17/agent-playbook/actions/workflows/check.yml/badge.svg"></a>
  <img alt="6 roles" src="https://img.shields.io/badge/roles-6-0891b2">
</p>

<p align="center">
  <a href="#-roles">Roles</a> · <a href="#️-model-sets">Model sets</a> · <a href="https://github.com/pogorelov17/t3-boat">T3 Boat ↗</a>
</p>

```mermaid
flowchart TD
    request(["Owner · Request"])
    spec["Lead · Agree on the spec with the owner"]
    exec["Executor · Build, test, open a draft PR"]
    reviews["Two reviewers · Review the same commit, independently"]
    approve{"Both approve?"}
    ready["Ready for the owner"]
    merge(["Owner · Merge decision"])
    repair["Executor · Repair the finding"]
    arbiter["Arbiter · Settle the dispute"]
    decide(["Owner · Decides what happens next"])

    request --> spec
    spec --> exec
    exec --> reviews
    reviews --> approve
    approve -->|Yes| ready
    ready --> merge
    approve -->|Significant finding| repair
    repair -->|New commit| reviews
    approve -->|Reviewers disagree or a finding is disputed| arbiter
    arbiter -->|Significant finding holds| repair
    arbiter -->|No significant finding holds| approve
    approve -->|3 repairs did not fix it| decide

    classDef owner fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef work fill:#f0fdfa,stroke:#0d9488,color:#134e4a
    classDef review fill:#f5f3ff,stroke:#8b5cf6,color:#4c1d95
    classDef decision fill:#fff7ed,stroke:#d97706,color:#78350f

    class request,spec,merge,decide owner
    class exec,repair work
    class reviews,ready review
    class approve,arbiter decision
```

Agent Playbook is a ready-made team of coding agents: a lead who plans the work with you, an executor who builds it test-first, and two reviewers who independently review the submitted commit. Each role is the exact text its agent reads, plus its skills and models. It is plain Markdown and JSON, so any launcher can use it.

## 🧭 Roles

Each role lives in `roles/<role>/`: its `ROLE.md` and, where it has them, its own `skills/`. Files used by several roles live in `shared/`.

| | Role | Purpose | Instances |
| --- | --- | --- | :---: |
| 🧭 | `lead` | Talks to the owner; clarification gate, spec, plan, goal, dispatch, delivery. Never edits code, never merges. | 1 |
| 🛠️ | `executor` | Implements the plan test-first on a task branch and opens a draft pull request. | 1 |
| 🧐 | `reviewer` | Independently reviews one exact commit against the spec; returns `APPROVE` or `REQUEST_CHANGES`. | 2 |
| 🔎 | `scout` | Read-only code discovery; answers specific questions with paths and line numbers. | 1 |
| 📚 | `researcher` | Answers questions that need outside sources, with links, dates and confidence. | 1 |
| ⚖️ | `arbiter` | Settles disputed review claims by reproduction and recommends rulings on questions about the spec's meaning; cannot waive an approval. | 1 |

## 🔄 Delivery workflow

Who does what:

- **Owner** (you): asks for the change, approves the spec, and decides whether to merge. Only the owner merges.
- **Lead**: talks with you, writes the spec and the plan, sends the work to the other agents, and reports back to you. It never edits code and never merges.
- **Executor**: builds the change test-first on a task branch and opens a draft pull request. In a repair, an executor fixes only the findings it is given.
- **Two reviewers**: each checks the same commit on its own, without seeing the other's review, and answers "approve" or "request changes".
- **Arbiter**: settles disputes by rerunning the disputed claims on the same commit, and advises the lead on what the spec means. It cannot approve or reject the change.

How a change gets to you:

1. You and the lead agree on what to build. The executor builds it and opens a draft pull request.
2. Two reviewers check it independently. They ask for changes only for a significant problem (something that goes against the spec, breaks what used to work, or is likely to cause real damage, see [`shared/severity.md`](shared/severity.md)) or for a check the team can run but could not confirm. Everything else is ignored.
3. If the reviewers disagree, the arbiter settles the dispute.
4. A significant problem goes back to the executor for a fix, and the fix is reviewed again. Each problem gets up to 3 fixes; after that, you decide what to do.
5. When both reviewers approve the same commit, the pull request is ready for you to decide whether to merge.

Checks that only you can do are sent to you while the reviews run.

After you approve the spec, the lead contacts you only when it needs a check that only you can do, when a finding has used up its 3 repairs, when the pull request is ready, when the spec itself must change, or when the work is blocked on something only you can provide or approve.

The exact rules are in the role files: [`roles/lead/ROLE.md`](roles/lead/ROLE.md) (delivery flow), [`roles/executor/ROLE.md`](roles/executor/ROLE.md), [`roles/reviewer/ROLE.md`](roles/reviewer/ROLE.md), [`roles/arbiter/ROLE.md`](roles/arbiter/ROLE.md) and [`shared/severity.md`](shared/severity.md).

## 🎛️ Model sets

A model set picks a provider (`codex` or `claude`), a model family and an effort for each role; a launcher resolves the family to its newest release. A role with two instances has a list of two entries. The table shows each entry's family ID and effort; the provider is in the set file.

| Role | `codex-only` | `claude-only` | `codex+claude` |
| --- | --- | --- | --- |
| 🧭 lead | `astra` high | `opus` high | `astra` high |
| 🛠️ executor | `sol` medium | `opus` high | `opus` high |
| 🧐 reviewer 1 | `astra` high | `fable` high | `fable` high |
| 🧐 reviewer 2 | `sol` high | `sonnet` high | `astra` high |
| 🔎 scout | `luna` low | `haiku` medium | `haiku` medium |
| 📚 researcher | `sol` high | `opus` high | `sol` high |
| ⚖️ arbiter | `astra` xhigh | `fable` high | `astra` xhigh |

## Use it

**With T3 Boat.** [T3 Boat](https://github.com/pogorelov17/t3-boat) runs this team from a T3 Code chat, each worker on its own disposable VM.

**With another launcher.** Load each agent's bundle from `team.json`, as [docs/bundles.md](docs/bundles.md) explains.

## Learn more

- [How a bundle is assembled](docs/bundles.md): `team.json`, `--print`, notes for launchers.
- [The `ROLE.md` contract](docs/role-contract.md): the rules every role file follows.
- [Contributing](docs/contributing.md): validating, changing or adding a role.

## License

MIT. See [LICENSE](LICENSE).
