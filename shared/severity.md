# Severity

A review finding is a significant finding, written `[SIGNIFICANT]` at the start of the finding in a report. There is no other class. An observation that establishes no ground of a significant finding is not a finding: it is ignored. Reason: delivery must converge in a few review rounds; spec violations, regressions and findings that are likely to happen and cause real damage still stop the merge, and nothing else holds the pull request open or reaches the owner.

## Threat model

Judge every finding against the spec's threat model. The threat model is the one stated anywhere in the approved spec: in its section "Threat model and quality bar", under its Decisions, or in any other part of it. Only when the spec states none, the default of the spec template applies: the local machine and the project's own files are trusted, and injected I/O faults are out of scope.

What the spec states anywhere about normal operation is part of its threat model. A scenario that the spec says happens in normal operation is normal use, even when the spec also says, in general terms, that the same thing is trusted.

## [SIGNIFICANT]

A finding is significant when it does at least one of these:

- **(a)** it violates a decision or an acceptance criterion of the spec;
- **(b)** it breaks behaviour that existed before the change;
- **(c)** it is likely to happen and causes real damage.

**Likely** means it reproduces with high probability within the spec's threat model, in normal use or after a plausible failure: a network error or timeout, a documented or observed response of an external service, a process restart, a user mistake.

**Real damage** means harm of any kind to the user or the system, for example:

- a wrong calculation or result;
- corrupted, lost or inconsistent state or data;
- loss or misdirection of money or assets;
- exposure of a secret;
- an irreversible action done twice, or done without the required approval;
- a false statement to the user about the state of things;
- a function the user relies on that stops working.

A purely cosmetic effect is not real damage. For example, a display glitch that changes no data or state and is gone on the next refresh is purely cosmetic. A value shown to the user that is wrong every time it is shown is not cosmetic: it is a wrong result.

A finding claimed under (c) states its preconditions and why they are likely. Without them, (c) is not established.

Grounds (a), (b) and (c) are evaluated independently. For (a), the finding identifies the applicable decision or acceptance criterion and shows how the change violates it. For (b), it shows the behaviour before the change and how the change breaks it under the same conditions. Either ground is sufficient, including when its triggering condition is rare. The likelihood and damage requirements apply to (c) only. An out-of-scope fault alone establishes neither a spec violation nor a regression.

When a scenario is not likely, it is not significant under (c), however bad its consequence would be. It is significant only if it establishes (a) or (b).

## Everything else is ignored

An observation that establishes none of (a), (b) and (c) is not a finding. Examples:

- a rare case that needs an unlikely coincidence;
- another program editing the project's files at the same time;
- injected I/O faults, such as `EIO` or a partial write;
- values from an external service that are neither documented nor observed;
- a purely cosmetic effect;
- naming, comments, formatting, duplication.

These are examples, not exemptions. A case like these is still a significant finding when it establishes a ground: for example, when the spec states that it happens in normal operation, or when a test shows that the change breaks prior behaviour under it.

Such an observation is not reported as a finding. It does not affect the verdict. It is not fixed in the pull request. It is not filed anywhere. It is not sent to the owner.

## Only with evidence

Report a significant finding only when you can state its ground with evidence. When you cannot, there is no finding. Do not inflate uncertainty into a significant finding. Reason: a significant finding costs a whole repair attempt and two reviews.

Whether a claim is significant can be disputed. The arbiter rules on such a dispute (`roles/arbiter/ROLE.md`).

## Writing a finding

```
[SIGNIFICANT] (c) src/submit.py:88 - a timeout after an external service accepted an irreversible request is reported as "nothing was done".
Preconditions: the service accepts the request, then its reply times out; a network timeout is a plausible failure, so this is likely.
Consequence: the user is told nothing happened and may repeat the action: a false statement about the state of things, and an irreversible action done twice.
Evidence: `<test runner> tests/test_submit.py` (timeout test only) -> 1 failed: expected "done, unconfirmed", got "nothing was done"
          (from a modified copy: this test added in a throwaway copy of the tree).
```

A significant finding names the ground it rests on: (a), (b) or (c).

## Worked examples

Generic cases. Unless a case says otherwise, the spec's threat model is: the local machine and the project's own files are trusted, and injected I/O faults are out of scope.

- An external service's observed or documented response differs from what the code assumes (a code, a field name, a format), so a function the spec requires fails every time it is used: **significant** under (a); the required function does not work.
- A step the spec requires, such as an approval or confirmation dialog, cannot be completed in normal use, for example because it closes on a timer while the user is still reading it: **significant** under (a); normal use reaches it.
- After an irreversible action is done at an external service, a network error or an error reply from a later call makes the tool tell the user that nothing happened: **significant** under (c); a network or service error is a plausible failure, so it is likely, and a false statement about whether an irreversible action happened is real damage.
- A command that worked before the change now fails: **significant** under (b).
- An injected `EIO` or a partial write while writing a local file changes the reported state: **not significant**, so not a finding; injected I/O faults are out of scope, so the case is not likely and (c) is not established, and the out-of-scope fault alone establishes neither (a) nor (b).
- A test on the base commit shows that a local file survives an injected `EIO`, and the same test on the head commit shows that it is now lost: **significant** under (b); the test shows the prior behaviour and how the change breaks it under the same conditions, so the out-of-scope trigger does not matter.
- Another program replaces one of the project's files with a symbolic link while the tool runs: **not significant**, so not a finding; another program editing the project's files at the same time is ignored, the local machine and the project's own files are trusted, and nothing in the spec says this happens.
- Another program replaces one of the project's files with a symbolic link while the tool runs, as above, but the spec states under its Decisions that other local programs may modify the project's files in normal operation, and the replacement loses user data: **significant** under (c); the spec's own statement makes the scenario normal use, so it is likely, and lost data is real damage.
- An external service returns a value that is neither documented nor observed, and the code misreads it: **not significant**, so not a finding; the value is not a documented or observed response, so the case is not likely.
- A new view briefly shows a duplicate row on a normal refresh, and the row is gone on the next refresh; no decision or acceptance criterion governs that display, and no data or state changes: **not significant**, so not a finding; the glitch is likely, but it is purely cosmetic, so there is no real damage, and neither (a) nor (b) is established.
- A computed total shown to the user is wrong every time for a common input, for example 1% too low whenever a fee applies; no decision or acceptance criterion covers that total: **significant** under (c); a common input makes it likely, and a wrong calculation is real damage.
- After a normal process restart, a list of pending operations is empty although operations are still pending; no decision or acceptance criterion covers the restart: **significant** under (c); a process restart is named as likely, and lost state and a false statement to the user about the state of things are real damage.
- A misleading variable name, a stale comment, two copies of the same code: **not significant**, so not a finding.
