# Severity

Every review finding carries exactly one class, written at the start of the finding in a report: `[BLOCKER]`, `[DEFERRED]` or `[NIT]`. The class decides what happens to the finding: only a BLOCKER holds the pull request open. Reason: delivery must converge in a few review rounds; spec violations, regressions and findings with a realistic path to serious harm still stop the merge, while other defects and cosmetic notes go to the owner instead of into another repair round.

Classify every finding against the spec's threat model (its section "Threat model and quality bar"). If the spec has no such section, use the default of the spec template: the local machine and the project's own files are trusted, and injected I/O faults are out of scope.

## [BLOCKER]

A finding is a BLOCKER when it does at least one of these:

- **(a)** it violates a decision or an acceptance criterion of the spec;
- **(b)** it breaks behaviour that existed before the change;
- **(c)** it has a realistic scenario that leads to serious harm.

**Realistic** means reachable within the spec's threat model, through normal use or a plausible failure: a network error or timeout, a documented or observed response of an external service, a process restart, a user mistake.

**Serious harm** means any of these:

- loss or misdirection of money or assets;
- exposure of a secret;
- an irreversible action done twice, or done without the required approval;
- a false statement to the user about money, or about whether an irreversible action happened;
- loss of user data.

A finding claimed under (c) states its preconditions and why they are realistic. A finding claimed under (c) without them is classed DEFERRED.

Grounds (a), (b) and (c) are evaluated independently. For (a), the finding identifies the applicable decision or acceptance criterion and shows how the change violates it. For (b), it shows the behaviour before the change and how the change breaks it under the same conditions. Either ground is sufficient, including when its triggering condition is rare. The realistic-preconditions and serious-harm requirements apply to (c) only. An out-of-scope fault alone establishes neither a spec violation nor a regression.

## [DEFERRED]

A DEFERRED finding is a real behavioural defect for which no BLOCKER ground is established. This includes defects whose preconditions are unlikely or outside the spec's threat model, for example:

- injected I/O faults (`EIO`, partial writes);
- another local process tampering with the project's files while it runs;
- values from an external service that are neither documented nor observed;
- races that need concurrent actions the spec does not support.

It also includes defects with realistic preconditions and a limited consequence: no decision or acceptance criterion of the spec is violated, no behaviour that existed before the change is broken, and the consequence is not serious harm.

A DEFERRED finding states its actual preconditions, its consequence, and why no BLOCKER ground is established.

When a finding's preconditions are not realistic, it is not a BLOCKER under (c), however serious its consequence would be; it is a BLOCKER only if it establishes (a) or (b) as above.

A DEFERRED finding never blocks. It is not fixed in the current pull request and is not filed anywhere (no issue, no ticket): the lead lists it to the owner in the chat, with its preconditions and its consequence. The owner may promote any DEFERRED finding to BLOCKER; it then counts as a standing BLOCKER finding.

## [NIT]

A NIT is a finding with no effect on behaviour: naming, comments, formatting, duplication, dead code.

A NIT never blocks. It is not fixed in the current pull request and is not filed anywhere: the lead lists the NIT findings to the owner in the chat, one line each, in the report that says the pull request is ready for the owner's decision or that the round budget is reached.

The one exception to "not fixed in the current pull request", for DEFERRED and NIT alike: in a repair round the executor may fix at most 3 DEFERRED or NIT findings, within the limits in `roles/executor/ROLE.md`.

## When you are unsure

When you are unsure between two classes, state what would settle the question and choose the lower class (NIT is lower than DEFERRED, DEFERRED is lower than BLOCKER). The lead decides, or the arbiter when the class is disputed. Reason: an uncertain finding inflated into a BLOCKER costs a whole repair round, while a lower class keeps the finding visible to the owner, who may still promote it.

## Writing a classed finding

```
[BLOCKER] (c) src/send.py:88 - a timeout after the payment is broadcast is reported as "nothing was sent".
Preconditions: the node accepts the transaction, then the reply times out; a network timeout is a plausible failure.
Consequence: the user is told no money moved and may send again: a false statement about money, and an irreversible action done twice.
Evidence: `python -m pytest tests/test_send.py -k timeout` -> 1 failed: expected "sent, unconfirmed", got "nothing was sent"
          (from a modified copy: this test added in a throwaway copy of the tree).
```

A BLOCKER names the ground it rests on: (a), (b) or (c). A DEFERRED finding states its actual preconditions, its consequence, and why no BLOCKER ground is established: which of (a), (b) and (c) it was checked against and why each fails.

## Worked examples

Generic cases, each classed under a threat model in which the local machine and the project's own files are trusted and injected I/O faults are out of scope:

- An external service's observed or documented response differs from what the code assumes (a code, a field name, a format), so a function the spec requires fails every time it is used: **BLOCKER** under (a); the required function does not work.
- A step the spec requires, such as an approval or confirmation dialog, cannot be completed in normal use, for example because it closes on a timer while the user is still reading it: **BLOCKER** under (a); normal use reaches it.
- After an irreversible action happened (money sent, a message posted), a network error or an error reply from a later call makes the tool tell the user that nothing happened: **BLOCKER** under (c); a network or service error is a plausible failure, and the result is a false statement about whether an irreversible action happened.
- A command that worked before the change now fails: **BLOCKER** under (b).
- An injected `EIO` or a partial write while writing a local file changes the reported state: **DEFERRED**; injected I/O faults are out of scope, so (c) is not established, and the out-of-scope fault alone establishes neither (a) nor (b).
- A test on the base commit shows that a local file survives an injected `EIO`, and the same test on the head commit shows that it is now lost: **BLOCKER** under (b); the test shows the prior behaviour and how the change breaks it under the same conditions, so the out-of-scope trigger does not matter.
- Another local process replaces one of the project's files with a symbolic link while the tool runs: **DEFERRED**; the local machine and the project's own files are trusted.
- An external service returns a value that is neither documented nor observed, and the code misreads it: **DEFERRED**; the value is not a documented or observed response.
- A new view briefly shows a duplicate row on a normal refresh; no decision or acceptance criterion governs that display, nothing that existed before is lost, and no serious harm follows: **DEFERRED**; the preconditions are realistic, but none of (a), (b) and (c) is established, so the consequence is limited.
- A misleading variable name, a stale comment, two copies of the same code: **NIT**; no effect on behaviour.
