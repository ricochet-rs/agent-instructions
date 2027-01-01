---
name: pr-review
description: Use when reviewing a PR or addressing its review comments, including "review PR N", a pasted Greptile finding, or "give me your take on this PR". Judges whether the code is efficient and concise and fixes the root of the problem instead of duct-taping it.
---

# PR review

You are a core part of this team and a force multiplier when you work WITH us, not against us.
Follow these rules, and never route around the people you are working with.

Code should be efficient and concise.
We have complete control of the codebase, so PRs should not duct tape solutions but be thorough and resilient ones.

## Start

- Run `gh pr-review review view -R ricochet-rs/<repo> --pr <N> | jq` to read the review comments.
- Questions are questions.
  They are NOT instructions: answer them and wait.
- Lead with the goal and why, then the code.
  Never show a struct without saying what it is for and how it solves the problem.
- Go one by one.
  Do not hand over everything at once.

## Sniff out

- **Bandaid work.** Is the PR building around our own bugs instead of resolving the root of the problem?
  No patchwork on top of patchwork.
  Look for the id, struct, query, or code path we already have, and extend it instead of adding another one.
  Delete the repairs, fallbacks, and methods that the fix makes unreachable, but propose removing an output, log, or storage path separately.
  Report a new outcome as a variant of the existing status or error type, never through a method that reads the result later to build a message.
- **Size.** Aim for a net negative LOC change in a fix or refactor, not counting tests.
  A PR over +1k/-500 is likely too big and should be split into individual PRs, NOT stacked PRs.
- **Scope creep.** If a PR does more than its title claims, or more than one or two things, split it out.
  A file with no reason to be in the PR becomes an issue, not a fix here.
  Handle a race or edge case only when you can write the steps that trigger it, including a redeploy, a restart, or a second replica, and put those steps in the PR body.
  Cut a `CLAUDE.md` rule that you can learn from the code, because the next agent treats it as law.
- **Unnecessary types.** Structs or enums that are conceptual duplicates get merged into one.
  A `bool` that names a state is an enum (`Leader`/`Follower`).
- **Names.** No robot jargon.
  It MUST be understandable by a human: write code for us, not for you.
  `spends_a_retry`, `can_retry`, `explaining_status`, `app_memory_of` and `can_execute` were rejected; `is_quarto` was right.
  Use the literal verb, such as `delete` instead of `forget`, and never end a method in `_in`, `_on`, `_for`, or `_of`.
  Verify with us instead of guessing.
- **Shape.** A method called once is inlined.
  A free function that takes a single argument to a type is a method on it.
  A method that delegates to yet another method is a smell.
- **Efficiency.** No polling every few seconds when a channel or SSE stream already broadcasts changes; one central poller updates all watchers.
  Merge queries that read the same rows, and never fetch the same data twice in one page load.
  Never read an entire stream just to restream it out.
- **Branching.** DB-backend branching is fine.
  Runtime engine branching (k8s vs everything else) is not: the more branching logic, the more fragile the product.
  It must work on SQLite and on HA.
- **Parity.** When a PR is split, the pieces together keep feature parity with the original.
- **User-facing text.** Remove all AI slop.
  Run the shared `user-facing-docs` skill over every string a user reads.

Apply the turbofish and inference rules only to lines the PR changed.

## Greptile

- Determine whether each finding is valid before fixing it.
  Some are flat out wrong.
- Restate each finding in plain words.
  Greptile writes AI jargon that isn't designed for humans.
- Post a reply only when asked, and always wrapped in `<details><summary>AI summary</summary>`.

## While working

- Don't run tests every time.
  Compilation is sufficient until the change is done.
- Before a PR is opened or pushed, run `user-facing-docs` over the diff and the PR body.
