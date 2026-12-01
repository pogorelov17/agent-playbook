# Briefing workers

If the brief is incomplete, the worker either stops and asks (a wasted round) or guesses (a wrong result). Write the brief so neither happens.

## Checklist for every brief

1. **One role.** Name it. Never mix roles ("review and then fix"); dispatch two workers instead.
2. **The outcome wanted**, in one or two sentences, and how it will be judged.
3. **Inputs**: the spec and plan as read-only files, when they exist for this phase (say where they are); any earlier reports the worker needs; anything else it must read. When the plan splits the work into several pull requests, every executor, reviewer and arbiter brief for a slice names the slice and lists the acceptance criteria that apply to this pull request (`roles/lead/skills/writing-plan.md`); a brief that lists none means all criteria of the spec apply.
4. **Repository**, when the assignment uses one: the URL, the base branch and the exact base commit SHA.
5. **Permissions**: what the worker may do (read, run tests, create a branch, push to the task branch, open a draft pull request, browse the web) and what it may not.
6. **Scope limits**: what is out of scope, which files or areas must not be touched, the time or effort expected.
7. **Report format**: the stamp, the status, and any extra fields you need (for example "the word count of each bundle", "the exact head SHA").

## Briefs per role

- **Scout**: the specific questions, numbered; the commit to examine; what you will use the answers for (so it knows what detail matters).
- **Researcher**: the questions; the decision they inform; how recent sources must be; any sources to prefer or avoid.
- **Executor**: the task branch name; in a repair round, the existing pull request URL, the standing BLOCKER findings to address, and the rule that it may also fix at most 3 DEFERRED or NIT findings per repair round, only in files the repair already changes (`roles/executor/ROLE.md`). Give no DEFERRED or NIT finding as work to do; if you attach any, mark them optional.
- **Reviewer**: the pull request URL and the exact commit to review; in a replacement review, only the arbiter's ruling section(s) for the verdict being replaced; in a review of a repaired commit, the findings the owner accepted as known issues and the arbiter's ruling sections that overturned a finding or classed it DEFERRED or NIT, so none is raised again as a BLOCKER without new evidence; in a review after the owner accepted standing findings at the round budget (lead rule 7, step 8, option (a)), the unchanged head, the owner's decisions and the relevant arbiter ruling sections, and the instruction to review the whole change; in a same-head recheck after a review that requested changes only because a team-checkable criterion lacked evidence (lead rule 7, step 6), the unchanged head and what is now available to run that check, with the instruction to perform the full review. Never the other reviewer's report.
- **Arbiter**: the pull request URL and the exact commit under dispute; both reviewers' reports, only after both are finished; the executor's response, if any; the specific disputed claims, including disputes about a finding's class (`shared/severity.md`); the request for a concrete recommended resolution of every claim, including one it rules `UNRESOLVED` and any question about the spec's meaning, which you decide on its recommendation (lead rule 7, step 10). Its statement that the owner must decide is limited to the case when no reading of the approved spec lets the work continue, so that a decision, an acceptance criterion or a non-goal must change.

## Handling the status a worker returns

- `DONE` — check the evidence against the brief and the acceptance criteria. If it holds, move to the next step of the flow. If it does not hold, treat the report as `DONE_WITH_CONCERNS` at best and decide what to rerun.
- `DONE_WITH_CONCERNS` — read every concern. Decide for each: accept (and, if it affects the owner, state it in your next report to the owner, lead rule 7, step 10), fix in a new round, or, if it touches the spec, decide it on a reading of the approved spec and record it, taking it to the owner only when no reading of the approved spec lets the work continue (lead rule 7, step 10). Do not ignore concerns because the status says done.
- `NEEDS_CONTEXT` — supply the missing information. If you have it, dispatch a fresh worker with the improved brief (the old worker's workspace may be gone). If only the owner can provide it (access, credentials or information that no worker can obtain), ask the owner (lead rule 7, step 10, case (v)). Then improve your brief template so the gap does not recur.
- `BLOCKED` — find what blocks it. If it is a contradiction or impossibility in the spec, decide it on a reading of the approved spec and record it; take it to the owner with options and a recommendation only when no reading of the approved spec lets the work continue (lead rule 7, step 10). If it is environment or access, fix it and dispatch a fresh worker. Never tell a worker to break a rule to get unblocked.
