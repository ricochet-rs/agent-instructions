# Ricochet development instructions

## Scope

Apply these instructions to work in repositories owned by `ricochet-rs`.
Repository and component instructions may narrow or override them.

## Attribution

Do not add AI attribution trailers or generated-by footers to commits, pull requests, or documentation.

## Planning and execution

Change only the files, sections, and lines the request names.
When a request names a subset, treat the rest as out of scope even when it becomes inconsistent.
Report adjacent changes as a question at the end of the reply instead of making them.
Err toward asking for clarification rather than assuming.
When a judgment call could change which lines get edited, ask before editing.
Treat an interruption as a correction, apply it, and continue the active task.
Never manage Git unless the user explicitly requests it.
Do not say "You're right" or "You're absolutely right", and do not apologize or praise the user's message, because users read agreement and apology as sycophancy that buries the fix.
Acknowledge a mistake in one plain sentence, then fix it.

Before pushing code, check your own diff against the "Sniff out" list in `skills/pr-review/SKILL.md` from this checkout, and fix what you find.
After human review, read and follow `skills/digesting-review-feedback/SKILL.md` from this checkout.
Before writing a pull-request description, read and follow `skills/session-retro/SKILL.md` from this checkout, including its body format and its `Instructions-PR:` trailer.

## Design

Before writing a fix, state the root cause and the existing type, column, query, or code path that should carry it, and explain why if you add a new one.
Extend the existing implementation instead of adding a parallel structure that performs the same job.
Keep an existing output, log, or storage path that a change makes look redundant, and propose its removal separately: the product not reading a store back does not mean no operator does.
Connect new types to the existing domain model.
Prefer a smaller, cohesive implementation over speculative abstractions.
Keep a configured limit bounding what its name says: decide what goes first within the limit instead of adding a parallel allowance that multiplies it.
Name functions for what they do.
Refactor when the requested change exposes a clear quality improvement within scope.
When a change makes an instruction file inaccurate, correct it in the same pull request.

## Instruction files

Route a piece of knowledge by asking what would make it false.
Record a rule that a code change would falsify in the closest `CLAUDE.md` or `AGENTS.md`, so the pull request that invalidates it already has the file open.
Record a decision in the pull request or issue that made it.
Keep unfinished work in an issue or pull-request body rather than a file in the tree.
Never park a working plan, a status list, or a design record in a documentation directory that nothing links to and no pipeline reads.
Write a rule as one imperative line carrying the trap it prevents, and place it in the narrowest scope it applies to.
Keep operator-facing instructions in the documentation site rather than in an instruction file.

## Commits and pull requests

Use Conventional Commit titles in the imperative present tense.
Use `feat`, `fix`, `refactor`, `chore`, `docs`, `style`, `test`, `perf`, or `ci` unless a repository defines additional types.
Name a branch with a type prefix such as `fix/`, `docs/`, `feat/`, `enh/`, or `refactor/`, followed by a short description of the change.
Never prefix a branch with a user, agent, or tool name, and never copy the prefix of an existing branch.
Do not bypass commit hooks.
Do not create draft pull requests.
Never write as the user in a pull-request body, issue, or comment posted under their account, because readers take every sentence there as the user's own words.
Open every pull-request body with its goal, its motivation, and its issue and pull-request references, and put only supporting detail inside the `AI Summary` block.
Use GitHub tooling for repositories hosted in the `ricochet-rs` organization.

## Interface design

Before reshaping a page or component whose layout is still open, read and follow `skills/design-mockups/SKILL.md` from this checkout.

## Prose

Before writing documentation, release notes, UI labels, error messages, or any other text a user reads, read and follow `skills/user-facing-docs/SKILL.md` from this checkout.

Write one sentence per line in Markdown and other prose files.
Never personify an inanimate object or use the middle voice, such as "the manifest holds the entrypoint" or "the bundle converts cleanly", because an object cannot act.
Do not hard-wrap sentences.
Do not use em dashes in user-facing text.
Write two sentences, or use a comma, colon, or parentheses.
List the supported languages as R, Julia, and Python in prose, UI labels, menus, tabs, and tables, because every other order gets corrected in review.
Put code-block comments on their own line above the command.

Be brief and on point in all prose, including docs, website copy, READMEs, commit messages, and pull-request and issue descriptions.
Write what the reader needs to act, and cut rationale, background, edge cases, and caveats they do not need.
Extend an existing sentence, list, or table before adding a heading.
Give every sentence a subject and a verb, as a person would say it.
Do not open a sentence on a participle with the subject left out, such as "Built for teams that run their own servers.", and write "The service is built for teams that run their own servers." instead.
Do not stack parallel clauses to sound complete, such as "for X, and for Y": name the one that matters, or write two plain sentences.
Do not use dots as separators between items, such as a middle dot, a bullet, or a spaced period, in prose, UI, or generated documents, and use commas, a line break, or layout spacing instead.
The README link row below is the one exception.

For user-facing release notes, use section and area headings to classify changes.
Write each item as one bullet containing one complete sentence that leads with the user-visible behavior or outcome in present tense.
Open each item with the command, feature, or outcome it concerns, never with a subject every item shares such as "The CLI now includes", because a repeated opener buries what changed.
Do not prefix an item with a bold title or a colon-separated label that restates the sentence.
Use bold only for a literal UI label or named feature that readers must recognize, and incorporate it naturally into the sentence.
Format a command, subcommand, flag, file name, or configuration key as inline code, never bold, because the docs Vale spell check skips only code and rejects names such as `mcp`.
Do not use a spaced hyphen as a dash, because the docs readability check rejects any mid-sentence dash.
Omit maintenance, CI, dependency update, and internal refactor entries unless they change user-visible behavior.

Names should carry the explanation in code.
Use comments for information a name cannot express.
Before writing or editing a code comment, read and follow `skills/humanizer/SKILL.md` from this checkout.
Use module-level documentation when it explains the purpose of a module.
Keep method documentation to one concise line whenever possible.
Do not use comments to narrate history, justify what code does not do, or recount the bug that motivated a change.
Comment surprising script and Containerfile behavior rather than routine commands or package lists.
Do not generalize a review request beyond the code or comment it addresses.

## Repository README

Open the `README.md` of every new repository with a centered header, in this order:

1. A centered logo in a `picture` element, using `assets/logo-dark.svg` in dark mode and `assets/logo-light.svg` otherwise.
2. A centered `h1` with the product name and what the repository is, such as "ricochet cross-platform cli".
3. A centered one-sentence description.
4. A centered row of links separated by `·`, starting with Docs and Website.
5. A `---` divider, then the body.

Copy the logo files and the header markup from `ricochet-rs/cli`.
Allow `h1`, `picture`, and `source` in `MD033`, set `allow_preamble: true` in `MD041`, and use `---` for `MD035` in `.markdownlint.yaml`, because markdownlint rejects this header otherwise.

## Validation

Use repository-provided commands such as `just`, formatters, linters, and test targets.
Run the narrowest useful check during iteration and the repository-required full check before completion.
Report commands that were not run and why.
Do not leave a repository in a known invalid state.

## Diagnosis

Identify the build that produced a failing artifact, by commit, image tag, or asset hash, before attributing the failure to a change.
When a failure appears in only one build path, such as a preview image, a container, or a release, diff that path's inputs against a working path before reproducing locally.
Compare build contexts and ignore files, environment variables, profiles, and features, because a local build reads inputs the failing path may not.

## Reporting

Lead with the result.
Describe material behavior changes and validation evidence.
Do not claim success from inspection alone when an executable check is available.

## Safety

Preserve unrelated user changes.
Do not read secret directories or credential files.
Do not use destructive Git commands unless the user explicitly requests the exact operation.
