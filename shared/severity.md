# Severity

A review finding is a BLOCKER, written `[BLOCKER]` at the start of the finding in a report. There is no other class. An observation that establishes no BLOCKER ground is not a finding: it is ignored. Reason: delivery must converge in a few review rounds; spec violations, regressions and findings with a realistic path to serious harm still stop the merge, and nothing else holds the pull request open or reaches the owner.

## Threat model

Judge every finding against the spec's threat model. The threat model is the one stated anywhere in the approved spec: in its section "Threat model and quality bar", under its Decisions, or in any other part of it. Only when the spec states none, the default of the spec template applies: the local machine and the project's own files are trusted, and injected I/O faults are out of scope.

What the spec states anywhere about normal operation is part of its threat model. A scenario that the spec says happens in normal operation is reachable through normal use, even when the spec also says, in general terms, that the same thing is trusted.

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

A finding claimed under (c) states its preconditions and why they are realistic. Without them, (c) is not established.

Grounds (a), (b) and (c) are evaluated independently. For (a), the finding identifies the applicable decision or acceptance criterion and shows how the change violates it. For (b), it shows the behaviour before the change and how the change breaks it under the same conditions. Either ground is sufficient, including when its triggering condition is rare. The realistic-preconditions and serious-harm requirements apply to (c) only. An out-of-scope fault alone establishes neither a spec violation nor a regression.

When a scenario's preconditions are not realistic, it is not a BLOCKER under (c), however serious its consequence would be. It is a BLOCKER only if it establishes (a) or (b).

## Everything else is ignored

An observation that establishes none of (a), (b) and (c) is not a finding. Examples:

- unlikely or out-of-scope preconditions, such as injected I/O faults (`EIO`, partial writes), another local process tampering with the project's files, or values from an external service that are neither documented nor observed;
- a limited consequence: realistic preconditions, but no decision or acceptance criterion violated, no prior behaviour broken, and no serious harm;
- naming, comments, formatting, duplication.

Such an observation is not reported as a finding. It does not affect the verdict. It is not fixed in the pull request. It is not filed anywhere. It is not sent to the owner.

## Only with evidence

Report a BLOCKER only when you can state its ground with evidence. When you cannot, there is no finding. Do not inflate uncertainty into a BLOCKER. Reason: a BLOCKER costs a whole repair attempt and two reviews.

Whether a claim is a BLOCKER can be disputed. The arbiter rules on such a dispute (`roles/arbiter/ROLE.md`).

## Writing a finding

```
[BLOCKER] (c) src/send.py:88 - a timeout after the payment is broadcast is reported as "nothing was sent".
Preconditions: the node accepts the transaction, then the reply times out; a network timeout is a plausible failure.
Consequence: the user is told no money moved and may send again: a false statement about money, and an irreversible action done twice.
Evidence: `python -m pytest tests/test_send.py -k timeout` -> 1 failed: expected "sent, unconfirmed", got "nothing was sent"
          (from a modified copy: this test added in a throwaway copy of the tree).
```

A BLOCKER names the ground it rests on: (a), (b) or (c).

## Worked examples

Generic cases. Unless a case says otherwise, the spec's threat model is: the local machine and the project's own files are trusted, and injected I/O faults are out of scope.

- An external service's observed or documented response differs from what the code assumes (a code, a field name, a format), so a function the spec requires fails every time it is used: **BLOCKER** under (a); the required function does not work.
- A step the spec requires, such as an approval or confirmation dialog, cannot be completed in normal use, for example because it closes on a timer while the user is still reading it: **BLOCKER** under (a); normal use reaches it.
- After an irreversible action happened (money sent, a message posted), a network error or an error reply from a later call makes the tool tell the user that nothing happened: **BLOCKER** under (c); a network or service error is a plausible failure, and the result is a false statement about whether an irreversible action happened.
- A command that worked before the change now fails: **BLOCKER** under (b).
- An injected `EIO` or a partial write while writing a local file changes the reported state: **not a BLOCKER**, so not a finding; injected I/O faults are out of scope, so (c) is not established, and the out-of-scope fault alone establishes neither (a) nor (b).
- A test on the base commit shows that a local file survives an injected `EIO`, and the same test on the head commit shows that it is now lost: **BLOCKER** under (b); the test shows the prior behaviour and how the change breaks it under the same conditions, so the out-of-scope trigger does not matter.
- Another local process replaces one of the project's files with a symbolic link while the tool runs: **not a BLOCKER**, so not a finding; the local machine and the project's own files are trusted, and nothing in the spec says this happens.
- Another local process replaces one of the project's files with a symbolic link while the tool runs, as above, but the spec states under its Decisions that other local processes may modify the project's files in normal operation, and the replacement loses user data: **BLOCKER** under (c); the spec's own statement makes the scenario normal use, so it is realistic, and loss of user data is serious harm.
- An external service returns a value that is neither documented nor observed, and the code misreads it: **not a BLOCKER**, so not a finding; the value is not a documented or observed response.
- A new view briefly shows a duplicate row on a normal refresh; no decision or acceptance criterion governs that display, nothing that existed before is lost, and no serious harm follows: **not a BLOCKER**, so not a finding; the preconditions are realistic, but none of (a), (b) and (c) is established.
- A misleading variable name, a stale comment, two copies of the same code: **not a BLOCKER**, so not a finding.
