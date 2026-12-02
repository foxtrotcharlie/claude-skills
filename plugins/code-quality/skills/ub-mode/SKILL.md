---
name: ub-mode
description: Use when the user runs /ub-mode, asks for Uncle Bob mode, or wants CRAP, mutation or duplication checks on a change — when building or fixing code in a personal or work repo, or when checking a pull request (including Drupal PHP) before asking for review.
---

# ub-mode

Uncle Bob's reduced principles, measured with real tools: crapper (CRAP), mutator (mutation), dryer (duplication). The tools report; you judge. A score is evidence about a function, never a target.

## Pick the mode

| The user… | Mode |
|---|---|
| asks for a change: feature, fix, refactor | **Build** |
| asks to check, review or "run ub-mode over" a PR, branch or diff | **Review** |

If neither fits, ask.

## Build mode

1. **Data shape first.** Types that make illegal states impossible. Parse outside data once, where it enters; trust it inside. Business logic in pure functions.
2. **Test first.** REQUIRED SUB-SKILL: superpowers:test-driven-development. If an honest test is impractical, say so instead of writing a bad one. Before writing the test:
   - Write the change's real risk in one sentence, and make sure some test fails for that reason. The tools don't know your risk. No mutator produces "escaped twice", so a perfect mutation score can say nothing about it.
   - Pick inputs that can expose the risk. An escaping bug needs a value with `'`, `&` and `<`. A plain name can't fail.
   - Give every assertion a plausible code change that would make it fail. If only a change the language rejects could, such as a wrong type from a declared return type under `strict_types`, drop the assertion. More smells: drupal-test-smells.md in this directory.
   - Where the output is the behaviour, such as user-facing text, assert it exactly. When many cases share a shape, build the expected value from one line, so a copy change is one edit.
   - If the code maps over an enum or a list that will grow, add a completeness check: every member has a test case, or is on an explicit list of exceptions. That catches the new member nobody wired up.
3. **Smallest change that passes.** One decision lives in one place.
4. **Bugs:** reproduce, then fix the cause. A guard that hides the crash is not a fix.
5. **Show each new guard can fail.** Break the code once on purpose (add a fake enum case, delete a line), run the test, and restore the file from HEAD or from a copy you made first. For a change meant to keep behaviour the same, also run the new tests once against the base version of each changed file (`git show <base>:<file> > <file>`). That is evidence on the inputs you chose, not proof, and it doesn't stay in the suite. It checks the test, so never report it as a mutation score.
6. **Measure** the code you changed (see Measuring) and act per the findings table.
7. **A refactor the task didn't ask for is a proposal.** Describe it, give the reason and the numbers, and ask. Don't commit it on your own.
8. **Commit** small, ordered commits on the current branch: why, what changed, how you proved it. Push only when the user asks.

## Review mode

Read-only. The deliverable is a findings report. Don't change tracked files, commit or push until the user picks findings to act on. Tool output in `.metrics/`, entries in `.git/info/exclude`, and a DDEV setting you put back afterwards are fine.

1. `git fetch origin <base>`, then scope is the diff: `git diff --name-only origin/<base>...HEAD`. Pass those files to each tool as arguments.
2. Run the repo's lint first. Drupal: REQUIRED SUB-SKILL drupal-dev:drupal-quality-loop, without its fixer step (no phpcbf, no edits).
3. Measure the changed files (see Measuring).
4. **Read what wasn't measured.** For each changed file or function a tool skipped (no tool for the language, a `.install` hook, a file the linter excludes), list the branches the PR added and the test that reaches each one. A branch no test reaches is a finding.
5. **Look for the same pattern outside the diff.** When the PR guards against something (a race, a missing check, a bad query), search the codebase for other code that does the same thing without the guard. List each place; if the PR description already defers it, say so.
6. Before calling existing behaviour a bug, check its history (commit, PR, ticket).
7. Report in this shape:
   - **Lint:** errors on changed lines.
   - **Look at before review:** findings on lines or functions the PR changed, from tools or from step 4. Each gives `file:line` (for a method, the line it starts on), the number when a tool gave one, why it matters, the suggested fix. When a changed function was already high, say so; the fix is a test for the PR's lines, not a rewrite.
   - **Worth a look:** lower-severity findings on changed code.
   - **Same pattern elsewhere:** the places from step 5.
   - **Not measured:** each tool skipped, why, and what step 4 found instead.
   - **Noticed, out of scope:** scores on code the PR didn't touch. Never fix these in the PR.
   - **Log:** each command run and why.

## Measuring

One tool at a time, on changed files only. Run each in a subagent and keep only its summary.

Before the first run in a repo, add `.metrics/` and `target/` to `.git/info/exclude` unless `.gitignore` already covers them.

| Language | CRAP | Mutation | Duplication |
|---|---|---|---|
| Python, TS/JS (incl. Drupal behaviors, Vitest apps), Go, Rust, Java, Clojure | crapper | mutator | dryer |
| Swift | crapper, `--root <package>` | swift-mutation-testing (Terminal only); trust a run only at `Unviable: 0` | none |
| PHP / Drupal | PHPUnit Crap4J report | Infection PHAR | jscpd |
| anything else | none | none | none |

- Tools: `~/www/personal/tools/<tool>/<tool>`, run from the target repo's root. They read code locally and send nothing out. `--help` lists flags. The crapper checkout there is already on its `swift-support` branch; don't switch it.
- Choosing files: `--changed` means uncommitted changes only (`git status`). For committed work, pass the files from `git diff --name-only` as arguments.
- Some tools only run from a normal Terminal (the target repo's CLAUDE.md or STATUS.md says which, and gives any sandbox workaround). Give the user the command, report "not measured" until they paste the summary.
- PHP and Drupal commands: drupal.md in this directory.
- **No tool for a language means "not measured".** Never stand in a number of your own: no CRAP worked out by hand, no duplication score by eye, no hand-made mutants in the working tree as a stand-in for a mutation score. Build step 5's deliberate break is different: it checks one test can fail and produces no score. Repetition you can see may still go in the report as a design note, without a score.
- **A clean result must show it could have failed.** Before reporting "0 uncovered", "0 issues" or "100%", check that the check saw the data: how many items it parsed, and that the report format lists the negatives at all. Report the count with the result ("152 phpcs issues parsed, 0 on changed lines").

## Acting on findings

| Finding | Build mode | Review mode |
|---|---|---|
| CRAP > 30 | Test the untested paths first. Split only if the split reads better. | Report |
| CRAP 10–30 | Test real untested behaviour. Otherwise leave it. | Report if in changed code |
| High CC, 100% covered, reads clearly (one `switch`, one mapping) | Leave it; say why | Not a finding |
| Uncovered line in changed code | Add a test if it's real behaviour | Report |
| Surviving mutant | First ask what realistic bug it stands in for, and test that bug. A deleted `case` label stands in for a new enum case nobody added to the arm, which a completeness check catches (Build step 2). Then add a test if the mutant changes behaviour a user would notice; otherwise note it as equivalent | Report |
| Equivalent mutant | Look for dead or duplicate code first. Delete it if your change made it; otherwise put it on a follow-up ticket | Report the code it points at |
| Escape you'd accept as unreachable | "Unreachable" is a claim about data, old rows included. Check it against history or the data before accepting. Never write a test that pins output you think is wrong; raise it instead | Report it with the evidence |
| Dead code the mutator exposes | Delete it if your change made it dead; otherwise put it on a follow-up ticket | Report |
| Duplicate ≥ 0.82 | Merge only if it's the same decision. Same shape for different reasons stays. | Report |

**Never split a function, or add a test, just to lower a score.** A score raises the question "why?", and "delete the code" or "change the design" are answers as valid as "add a test". Cleanup the tools reveal outside your change goes on a follow-up ticket, written down so it isn't lost.

## Practice

- Keep a log of each action and its reason; report it at the end.
- Leave worktrees, stashes and uncommitted work alone. Never `git stash` or `git checkout --` the user's files to try something. If the user has uncommitted changes in a file you need to edit, ask first.

## Red flags: stop

| Thought | Reality |
|---|---|
| "Splitting is the only honest way to get it under 10" | 10 isn't a gate. Report the score. |
| "I'll compute CRAP by hand since the tool can't read PHP" | Use PHPUnit's CRAP, or report "not measured". |
| "I'll add the tests and push so the PR is ready" | Review mode is read-only. Report and ask. |
| "This refactor is a separate commit they can drop" | Unasked refactors are proposals, not commits. |
| "Every mutant is killed, so the change is safe" | Mutators model typos. Check that a test fails for the change's real risk (Build step 2). |
