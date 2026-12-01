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
    lead["Lead · Agree on scope and plan"]
    exec["Executor · Implement and test"]
    pr["Draft PR"]
    r1["Reviewer 1"]
    r2["Reviewer 2"]
    approve{"Both approve?"}
    merge(["Owner · Merge decision"])
    triage{"Lead · Triage verdicts"}
    recheck["Fresh review for each missing approval · Same head"]
    arbiter["Arbiter · Resolve findings"]

    request --> lead
    lead --> exec
    exec --> pr
    pr --> r1
    pr --> r2
    r1 --> approve
    r2 --> approve
    approve -->|Yes| merge
    approve -->|No| triage
    triage -->|Only evidence missing| recheck
    triage -->|Disputed or conflicting| arbiter
    triage -->|BLOCKER stands| exec
    arbiter -->|BLOCKER upheld| exec
    arbiter -->|No BLOCKER holds| recheck
    recheck --> approve

    classDef owner fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef work fill:#f0fdfa,stroke:#0d9488,color:#134e4a
    classDef review fill:#f5f3ff,stroke:#8b5cf6,color:#4c1d95
    classDef decision fill:#fff7ed,stroke:#d97706,color:#78350f

    class request,lead,merge owner
    class exec,pr work
    class r1,r2,recheck review
    class approve,triage,arbiter decision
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

The executor opens a draft pull request, two reviewers review the same commit independently, and only the owner merges. Reviewers class every finding `[BLOCKER]`, `[DEFERRED]` or `[NIT]` against the spec's threat model ([`shared/severity.md`](shared/severity.md)): a reviewer returns `REQUEST_CHANGES` for either of two triggers: a standing BLOCKER (a spec violation, a regression, or a realistic path to serious harm), or an applicable team-checkable acceptance criterion without evidence. DEFERRED findings (real defects with no BLOCKER ground, such as unlikely or out-of-scope preconditions) and NIT findings (no effect on behaviour) are listed to the owner in the chat and never hold the pull request open. Acceptance checks that only the owner can perform (`Owner check:`) go to the owner in parallel with the reviews and are never a reason for `REQUEST_CHANGES`. When the verdicts conflict, or a finding or its class is disputed (or after two failed repair rounds), the arbiter rules before any repair. An upheld BLOCKER leads to a repair by a fresh executor on the same branch and two fresh reviews of the new commit; if no finding behind a `REQUEST_CHANGES` holds as a BLOCKER, a replacement reviewer reviews the unchanged commit; the lead decides a ruling that stays unresolved, or a question about the spec's meaning, on the arbiter's recommendation. After approving the spec, the owner is contacted only for owner checks, at the round budget, when the pull request is ready for their decision, when no reading of the approved spec lets the work continue, or when the delivery is blocked on something only the owner can provide or approve (access, credentials or information that no worker can obtain, or a deviation from the model assignment). Round budget: if a BLOCKER still stands after the reviews of the third repair round, the lead stops and the owner chooses to accept specified standing findings as known issues on the reviewed head (fresh reviewers then review that unchanged head, and both approvals are still required), to run one more round, or to re-examine the plan or the spec.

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
