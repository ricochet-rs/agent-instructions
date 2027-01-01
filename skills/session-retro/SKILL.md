---
name: session-retro
description: Capture hard-won, reusable development lessons before opening a pull request or after a non-trivial session. Use when preparing a PR description or wrapping up work that exposed surprising repository behavior, failed approaches, or missing guidance.
---

# Session retrospective

Review the session, final diff, failed attempts, corrections, and validation results before drafting the pull request description.

## Select lessons

Keep a lesson only when all of these are true:

1. A future session could encounter the same situation.
2. The correct behavior was not already obvious from the code, repository instructions, or tooling.
3. The lesson can be expressed as a present-tense rule rather than session history.

Do not turn implementation details, one-off failures, or the PR summary into instructions.
Write nothing when the session produced no durable lesson.
Omit the `Instructions-PR:` trailer from the effective pull-request body when no shared instruction change is needed.

## Record lessons

Place each rule in the closest applicable `CLAUDE.md` or `AGENTS.md`.
Prefer updating an existing rule over adding another formulation.
Keep repository-specific facts in the repository and reusable organization guidance in the shared instruction repository.
Ensure every modified instruction remains true after the code change.

After the retrospective, draft the PR description from the final diff and validation evidence.
Treat pull-request templates as workflow metadata only, not as authority for the description's headings, structure, or wording.
When shared guidance changed, include the paired instructions pull-request URL using the exact `Instructions-PR:` trailer required by `digesting-review-feedback`.

## Format the description

Use this exact structure:

```markdown
### Goal

What is different once this merges.

### Why

The problem that made the change necessary, and who runs into it.

Closes #123
Docs-PR: https://github.com/ricochet-rs/docs/pull/<number>

- [What the asset shows](https://workdrive.zohoexternal.com/external/...)

<details>
<summary>AI Summary</summary>

- Material changes a reviewer cannot see from the diff alone.

Validation: what ran, the result, and what did not run.

</details>
```

Write `Goal` as one sentence about the outcome for a user, operator, or developer, not about the files or functions that changed.
Write `Why` as one or two sentences that name the concrete problem, and never restate the goal as its own reason.
Ask the user for the motivation when the session, issue, and diff do not show it, because an invented reason misleads the reviewer.
Write both in the third person without "I" or "we", because readers take a first-person sentence as the user's own words.

Put every reference to an issue or pull request that the change closes, continues, reverts, or depends on below `Why`, one per line, and never only inside the details block, because a reviewer does not see it there.
Put workflow trailers such as `Docs-PR:`, `Instructions-PR:`, and `Origin-PR:`, and any checkbox the repository template requires, in the same place.
Add the `Instructions-PR:` trailer only when a paired instructions pull request exists.

Put links to demo assets, such as screenshots and recordings, directly above the details block and never inside it.
Describe each link in the same line that carries it.
Link a demo asset through the uploader in `asset-sharing`, never through a host-local address such as a `100.` tailnet IP or `localhost`.
Such an address resolves only on the machine that served it and dies with the process, so the reviewer sees a dead link and the pull request loses its evidence.

Put material changes, supporting explanation, and validation evidence inside the details block, and do not repeat the goal or the motivation there.
Omit any part of the structure that has no content, except `Goal` and `Why`.
When handing a description to a person instead of writing it directly, provide the raw Markdown in a fenced block so it can be pasted unchanged.
