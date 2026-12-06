# Worker brief template

Copy, fill in, delete what does not apply. The worker sees only this.

```text
Goal: <one sentence: the outcome, and why it matters>

Decided / ruled out: <choices the user or earlier work settled; approaches already tried and rejected>

Ownership: you own <paths or area>. Leave <paths> alone; they belong to <other worker>.
Workspace: work in your own worktree on branch <name>, not the user's checkout. <Read-only: change nothing.>

Constraints: commit as <identity> with <attribution lines>. <Do not push.> <No permission or settings changes; ask the coordinator.>

Bar: report only high-value findings (correctness, security, missing acceptance checks); skip style and taste. See fd-review.

Verify: run <exact commands>. Done means they pass and you paste the tail of the output.

Write full findings to <file path>.

Report back (short): a summary; counts; the top items; decisions needed from the user; what you skipped and why.
```

Reviewer brief: give the diff or branch and the plan or acceptance criteria. Do not include the builder's summary or its view of whether the change is correct.
