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
    exec["Executor · Build, test, run the live checks, open a draft PR"]
    reviews["Reviewer · Run the live checks first, then review the commit"]
    approve{"Approved?"}
    ready["Ready for the owner, known limitations listed"]
    merge(["Owner · Merge decision"])
    repair["Executor · Repair all standing findings"]
    recheck["Lead · Supply what a check needs; recheck only that check"]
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
    approve -->|A check could not be run| recheck
    recheck -->|Same commit| reviews
    approve -->|A finding is disputed| arbiter
    arbiter -->|Significant finding holds| repair
    arbiter -->|No significant finding holds| approve
    approve -->|Still a finding after 2 repair rounds| decide

    classDef owner fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef work fill:#f0fdfa,stroke:#0d9488,color:#134e4a
    classDef review fill:#f5f3ff,stroke:#8b5cf6,color:#4c1d95
    classDef decision fill:#fff7ed,stroke:#d97706,color:#78350f

    class request,spec,merge,decide owner
    class exec,repair work
    class reviews,recheck,ready review
    class approve,arbiter decision
```

Agent Playbook is a ready-made team of coding agents: a lead who plans the work with you, an executor who builds it test-first and proves it in the live environment, and a reviewer who checks the submitted commit, live checks first (two independent reviewers when the change handles money or secrets). Each role is the exact text its agent reads, plus its skills and models. It is plain Markdown and JSON, so any launcher can use it.

## 🧭 Roles

Each role lives in `roles/<role>/`: its `ROLE.md` and, where it has them, its own `skills/`. Files used by several roles live in `shared/`.

| | Role | Purpose | Instances |
| --- | --- | --- | :---: |
| 🧭 | `lead` | Talks to the owner; clarification gate, spec, plan, goal, dispatch, delivery. Never edits code, never merges. | 1 |
| 🛠️ | `executor` | Implements the plan test-first on a task branch and opens a draft pull request. | 1 |
| 🧐 | `reviewer` | Independently reviews one exact commit against the spec, live checks first; returns `APPROVE` or `REQUEST_CHANGES`. One reviewer per pull request; the second instance is used only in the money-or-secrets class. | 2 |
| 🔎 | `scout` | Read-only code discovery; answers specific questions with paths and line numbers. | 1 |
| 📚 | `researcher` | Answers questions that need outside sources, with links, dates and confidence. | 1 |
| ⚖️ | `arbiter` | Settles disputed review claims by reproduction and recommends rulings on questions about the spec's meaning; cannot waive an approval. | 1 |

## 🔄 Delivery workflow

Who does what:

- **Owner** (you): asks for the change, approves the spec, and decides whether to merge. Only the owner merges.
- **Lead**: talks with you, writes the spec and the plan, sends the work to the other agents, and reports back to you. It never edits code and never merges.
- **Executor**: builds the change test-first on a task branch, runs the live checks in the real environment, and opens a draft pull request. In a repair, an executor fixes only the findings it is given.
- **Reviewer**: checks the commit on its own, running the live checks first, and answers "approve" or "request changes". When the spec's project class is "handles money or secrets" (the money-or-secrets class), a second reviewer checks the same commit independently, and both must approve.
- **Arbiter**: settles an executor's evidence-backed dispute of a finding, and conflicting verdicts in the money-or-secrets class, by rerunning only the disputed claims on the same commit, and advises the lead on what the spec means. It cannot approve or reject the change, and it never raises new findings.

How a change gets to you:

1. You and the lead agree on what to build, including what counts as normal use and where the live environment is. The executor builds it, proves it with the live checks, and opens a draft pull request.
2. The reviewer runs the live checks first, then the other checks, then reads the change. It asks for changes only for a significant problem in normal use (something that goes against the spec, breaks what used to work, or is likely to cause real damage, see [`shared/severity.md`](shared/severity.md)) or for a check that ran and failed. A check it could not run is not sent to a repair: the lead supplies what is missing, and a reviewer reruns only that check on the same commit. A defect that needs a condition outside normal use is listed as a known limitation and does not block the merge. Everything else is ignored.
3. If the executor disputes a finding with evidence (or, in the money-or-secrets class, the two reviewers disagree), the arbiter settles the dispute.
4. Significant problems go back to the executor for a fix, and the fix is reviewed again. A pull request gets at most 2 repair rounds; after that, you decide: merge with the standing problems listed as known limitations, one more round, or re-examine the plan or the spec.
5. When the reviewer approves the commit (both reviewers in the money-or-secrets class), the pull request is ready for you to decide whether to merge, with its known limitations listed in the description.

Checks that only you can do are sent to you while the reviews run.

After you approve the spec, the lead contacts you only when it needs a check that only you can do, when a finding still stands after 2 repair rounds, when the pull request is ready, when the spec itself must change, or when the work is blocked on something only you can provide or approve.

The exact rules are in the role files: [`roles/lead/ROLE.md`](roles/lead/ROLE.md) (delivery flow), [`roles/executor/ROLE.md`](roles/executor/ROLE.md), [`roles/reviewer/ROLE.md`](roles/reviewer/ROLE.md), [`roles/arbiter/ROLE.md`](roles/arbiter/ROLE.md) and [`shared/severity.md`](shared/severity.md).

## 🎛️ Model sets

A model set picks a provider (`codex` or `claude`), a model family and an effort for each role; a launcher resolves the family to its newest release. A role with two instances has a list of two entries. The table shows each entry's family ID and effort; the provider is in the set file. Reviewer 2 is used only in the money-or-secrets class.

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
