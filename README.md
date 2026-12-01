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
    budget{"Owner · Finding still stands after 3 attempts"}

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
    triage -->|Significant finding stands, attempts left| exec
    triage -->|Finding used its 3 attempts| budget
    arbiter -->|Significant finding upheld, attempts left| exec
    arbiter -->|Significant finding upheld after 3 attempts| budget
    budget -->|a: accept, no further review| merge
    budget -->|b: more attempts| exec
    budget -->|c: re-examine| lead
    arbiter -->|No significant finding holds| recheck
    recheck --> approve

    classDef owner fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef work fill:#f0fdfa,stroke:#0d9488,color:#134e4a
    classDef review fill:#f5f3ff,stroke:#8b5cf6,color:#4c1d95
    classDef decision fill:#fff7ed,stroke:#d97706,color:#78350f

    class request,lead,merge,budget owner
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

The executor opens a draft pull request, two reviewers review the same commit independently, and only the owner merges. There is one class of finding, the significant finding, marked `[SIGNIFICANT]` ([`shared/severity.md`](shared/severity.md)): a spec violation, a regression, or a finding that is likely to happen and causes real damage within the spec's threat model (the one the spec states anywhere, or the template default when it states none). Everything else is ignored, including rare cases and purely cosmetic effects: it is not reported as a finding, not fixed in the pull request, not filed and not sent to the owner. A reviewer returns `REQUEST_CHANGES` for either of two triggers: a standing significant finding, or an applicable team-checkable acceptance criterion without evidence. Acceptance checks that only the owner can perform (`Owner check:`) go to the owner in parallel with the reviews and are never a reason for `REQUEST_CHANGES`. When the verdicts conflict, or a finding or whether it is significant is disputed (or when a finding still stands after its second repair attempt), the arbiter rules before any repair. An upheld significant finding leads to a repair by a fresh executor on the same branch and two fresh reviews of the new commit; if no finding behind a `REQUEST_CHANGES` holds as a significant finding, a replacement reviewer reviews the unchanged commit; the lead decides a ruling that stays unresolved, or a question about the spec's meaning, on the arbiter's recommendation. Repair budget per finding: each significant finding gets at most 3 repair attempts, and a significant finding first raised in a later round is a new finding with its own count of 3. When a finding still stands after its third attempt, the lead stops and the owner chooses to accept the standing finding and decide on the merge themselves, with no further review; to allow more repair attempts for that finding; or to re-examine the plan or the spec. After approving the spec, the owner is contacted only for owner checks, when a finding exhausts its repair budget, when the pull request is ready for their decision, when no reading of the approved spec lets the work continue, or when the delivery is blocked on something only the owner can provide or approve (access, credentials or information that no worker can obtain, or a deviation from the model assignment).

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
