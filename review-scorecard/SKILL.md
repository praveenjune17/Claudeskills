---
name: review-scorecard
description: Runs Claude Code's /code-review on a git diff, then reports a scorecard that scores 8 categories out of 10 (syntax errors, code smells, compliance violations, bugs, logical errors, performance bottlenecks, intent inconsistencies, security vulnerabilities), with every issue tagged by file and line, why it cost points, and how to fix it, ending in a VERDICT of PASS or GATING_REQUIRED. Works in any git repo. Use only when the user runs /review-scorecard or asks for a scored code review.
argument-hint: "[low|medium|high|xhigh|max] [PR number | branch | --staged] [--rules <file>] [--gate <file>]"
disable-model-invocation: true
---

# Review scorecard

A scored review of a git diff, for any repository. It runs `/code-review`, adds tool checks and the categories `/code-review` doesn't focus on, then scores everything with a fixed formula. It reviews only; it never edits code, commits or posts comments.

## 1. Work out the scope (diff only)

Parse `$ARGUMENTS`: first take out the optional flags `--rules <file>` and `--gate <file>` (they can appear anywhere), then read an optional effort level (`low|medium|high|xhigh|max`), then an optional target.

- `--rules <file>`: extra review rules, treated exactly like a root `REVIEW.md` (step 4). Where it conflicts with the repo's own `REVIEW.md`, the `--rules` file wins.
- `--gate <file>`: gate thresholds for the Verdict (step 6).
- Paths are relative to the repo root unless absolute. Read each file before anything else. If a file given with a flag is missing or can't be read, reply "Rules file not found: <path>" (or "Gate file not found: <path>") and stop. Never fall back to the defaults silently, because a CI gate must not pass on the wrong rules.

Find the default branch: `git symbolic-ref --short refs/remotes/origin/HEAD` with `origin/` removed; if that fails, `main` if it exists, else `master`.

| Target | Diff to review | Target to pass to /code-review |
|---|---|---|
| A PR number | `gh pr diff <N>` (needs `gh`; if missing or not signed in, say so and stop) | `<N>` |
| `--staged` | `git diff --staged` | none (current diff) |
| A branch name | `git diff <default>...<branch>` | `<branch>` |
| Nothing | `git diff <default>...HEAD`; if empty, `git diff HEAD` (uncommitted changes) | none (current diff) |

If the diff is empty, reply "Nothing to review: the diff is empty" and stop. Get the changed-file list with `--name-only`. Score only added or changed lines. Read surrounding code for context, but issues in unchanged code go under "Outside the diff" and are never scored.

## 2. Run /code-review

Call the Skill tool with skill `code-review` and args = the effort level (only if the user gave one) followed by the target from the table. Do not add `--comment`, `--fix` or `--max-findings`: those would post to the PR, edit files, or change the user's saved default.

Keep every finding it returns (file, line, summary, failure scenario, severity). Map severity: `important` → High or Medium (High if it harms users, data or compliance now; Medium if its reach is limited or there's a workaround); `nit` → Low; `pre_existing` → "Outside the diff". If /code-review fails or is unavailable, say so in "Checks run / not run" and continue with the steps below.

## 3. Tool checks (facts for the Syntax score)

Run what is already installed, on changed files only. Install nothing, don't run test suites or anything with side effects, and stop any single check after about 60 seconds.

- `.js` `.mjs` `.cjs`: `node --check <file>`
- `.ts` `.tsx`: `node_modules/.bin/tsc --noEmit` only if that binary exists; report only errors in changed files
- `.py`: `python3 -m py_compile <file>`
- `.json`: parse it (allow comments only in files that are meant to have them, such as `tsconfig.json`)
- `.sh` `.bash`: `bash -n <file>`
- `.yml` `.yaml`: parse with `python3 -c "import yaml,sys;yaml.safe_load(open(sys.argv[1]))"` only if PyYAML imports
- `.html`: extract each inline `<script>` (not `type="application/json"`) to a temp file in the scratchpad and `node --check` it; parse each `<script type="application/json">` block; note a missing `<!DOCTYPE html>` or `<html lang>`
- Secrets, all files: search added lines (`^+`) for API keys, tokens, private keys, passwords and `.env` content. Ignore words in prose or UI text and say why.

Record each check as passed, failed (with the error) or not run (with the reason).

## 4. Your own pass over the diff

`/code-review` concentrates on correctness bugs and project-rule breaks. Read the diff yourself for everything else:

- **Review rules:** read the root `REVIEW.md` and any `REVIEW.md` in the parent folders of changed files, plus any file a root `REVIEW.md` includes with an `@file` line. The local `/code-review` doesn't read `REVIEW.md`, so apply it here: its "always check" rules become checks in this pass, and its severity definitions, skipped paths and categories, and nit caps apply in step 5.
- **Compliance:** the project's own rules in `CLAUDE.md` (the root file and any in the parent folders of changed files), `AGENTS.md`, `CONTRIBUTING.md`, `SECURITY.md` and `.github/` templates, where they exist. If the repo has none, judge only clear legal and accessibility basics (licence headers the repo already uses, personal-data handling, obvious accessibility failures), and say no project rules were found.
- **Intent:** compare the code with the PR title and description (`gh pr view <N> --json title,body` for a PR), the commit messages (`git log <default>..HEAD`), any README or docs in the diff, code comments and UI text.
- **Security, performance and code smells:** use the definitions in step 5.

Verify every issue, including those from /code-review, by reading the code. Drop anything you can't tie to a specific line.

## 5. Classify, dedupe and score

Each issue goes in exactly one category. Merge duplicates (the same root cause reported twice) and keep the first line.

- **Syntax errors:** code or markup that won't parse or validate. Score from step 3's results, never guessed.
- **Code smells:** duplication, oversized functions or files, dead code, magic numbers, hard-to-read density, tight coupling.
- **Compliance violations:** breaks of the project's written rules (step 4).
- **Bugs:** crashes, hangs, unhandled errors, race conditions, null access.
- **Logical errors:** runs, but produces the wrong result, state or data.
- **Performance bottlenecks:** needless re-renders or writes, N+1 calls, unbounded loops or data growth, blocking work on the main thread.
- **Intent inconsistencies:** code that contradicts the PR description, README, commit messages, comments or UI copy.
- **Security vulnerabilities:** unescaped input (XSS, injection), secrets, data readable or writable by the wrong user, weak access rules, unsafe external calls.

Severity: **High** = harms users, data or compliance now. **Medium** = a real defect with limited reach or a workaround. **Low** = minor or cosmetic. Where `REVIEW.md` defines severity, skips paths or categories, or caps nits, its rules win: drop skipped findings, and keep only the first N Low findings when it caps nits at N (say how many were dropped).

Scoring: every category starts at 10. Each High costs 3, each Medium 2, each Low 1. The minimum is 0. Use "N/A" only when the diff contains nothing that category could apply to (for example no code at all for Performance).
**Overall** = weighted average of the scored categories, with Security, Bugs and Compliance counted twice. Round to one decimal.

## 6. Output (exactly this shape)

Start with one line naming what was reviewed (PR, branch or diff), the number of files and the number of diff lines.

## Scorecard
| Category | Score /10 | Issues |
|---|---|---|
One row per category, in this order: Syntax errors, Code smells, Compliance violations, Bugs, Logical errors, Performance bottlenecks, Intent inconsistencies, Security vulnerabilities. The Issues column reads like "1 high, 2 medium" or "None". Then a bold **Overall** row.

## Issues
Group by category, lowest score first; inside a category, most severe first. IDs: SYN-n, SMELL-n, COMP-n, BUG-n, LOGIC-n, PERF-n, INTENT-n, SEC-n.

**[ID] Severity · `file:line`** · source: code-review, scorecard pass or tool check
- **Why:** what is wrong and why it cost points, in plain words (quote the rule for compliance issues).
- **Fix:** a concrete change, with a short snippet when it helps.

A category with no issues gets one line: "No issues found."

## Outside the diff (not scored)
Pre-existing issues seen while reading context, or "None."

## Checks run / not run
One line per check: passed, failed, or not run and why. Include whether /code-review ran, and which rule files were applied (`--rules` file, `REVIEW.md`, `CLAUDE.md`, or none).

Then one line: the 1–3 fixes that would raise the Overall score most, and that `/code-review <target> --fix` can apply its own findings.

## Verdict
Apply these gate rules exactly. The verdict is **GATING_REQUIRED** if ANY rule triggers, otherwise **PASS**:
1. Any High-severity issue.
2. Any syntax check failed (a changed file won't parse).
3. A secret was found in added lines.
4. Security vulnerabilities, Bugs or Compliance violations scored below 6.
5. Overall is below 7.0.

Gate thresholds come from the first of these that exists, and replace rules 4 and 5: (a) the `--gate` file; (b) a "Gate" section in the `--rules` file; (c) a "Gate" section in `REVIEW.md` or in custom review rules supplied in the prompt or system prompt (which count as `REVIEW.md`); otherwise rules 4 and 5 apply as written. Rules 1–3 always apply. Ignore "N/A" categories when a gate rule says "every category". Name the gate source used in this section (for example "Gate: .review/gate-rules.md" or "Gate: skill defaults").
List each triggered rule with the issue IDs or scores behind it (for example "Rule 1: COMP-1 (High)"), or write "No gate rule triggered." For GATING_REQUIRED, add one line naming the fixes that would turn it into PASS.

The very last line of the whole output must be exactly one of these two lines, as plain text with no backticks, bold, bullet or trailing words, and nothing after it:

VERDICT: GATING_REQUIRED
VERDICT: PASS
