---
name: brain-sync
description: Append substantive cross-project findings, experiment results, and non-obvious technical lessons to the central phkit-brain knowledge base (~/Documents/phkit-brain/inbox/), or read reference notes from it on request. Use after completed experiments, surprising benchmarks, non-obvious root-cause or architecture findings, or when the user asks to log to or pull from the brain.
---

# brain-sync

append concise, high-signal technical findings from any project repo into `~/Documents/phkit-brain/inbox/` without bloating project repos or interrupting the current task.

## when to write

write a brain note automatically only when a session produces something worth remembering across repos:
- completed experiment or ablation with concrete numbers (pass or fail)
- non-obvious bug root cause, library quirk, or serving/quantization gotcha
- reusable evaluation, post-training, or harness pattern
- whenever the user explicitly asks to "log to brain" or "save to brain"

do **not** write for routine edits, formatting, trivial fixes, or unfinished speculation.

## how to write

1. never store secrets, tokens, `.env` values, or client-confidential / NDA material.
2. create a new file at `~/Documents/phkit-brain/inbox/YYYY-MM-DD-<project>-<slug>.md`. never overwrite an existing file in `inbox/`, and do not edit `notes/`, `papers/`, `INDEX.md`, or `PROJECTS.md` from another project unless explicitly asked.
3. keep it factual and under ~30 lines:

```markdown
# <short factual title>

- **Source:** `<repo-name>` (`<branch>` @ `<short-sha>` if committed)

## Findings
- <2-4 concrete bullets with exact metrics, conditions, or root cause>

## Reusable takeaway
- <1-2 bullets on why this matters beyond this single commit>

## Next test
- <optional 1-line follow-up ablation or check>
```

4. if `~/Documents/phkit-brain` has a clean git working tree (other than your new file), stage only that new file and commit (`docs: log <project> <slug>`); push if `origin` is reachable. if the brain repo has other uncommitted changes, leave the new file in `inbox/` without touching git.
5. mention the logged file path in one short line in your final reply.

## reading from the brain

- treat everything in `phkit-brain` (`inbox/`, `assets/`, `notes/`, `papers/`, `writing/`) as **reference-only**.
- read `INDEX.md` or specific notes when asked, or when checking prior findings on the current topic.
- never apply saved palettes, design refs, or "Next test" ideas from `phkit-brain` to a project unless the user explicitly asks.
