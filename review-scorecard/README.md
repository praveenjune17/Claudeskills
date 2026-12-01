# review-scorecard

Scored code review for a diff. It runs Claude Code's `/code-review`, adds syntax and secret checks and its own pass, scores 8 categories out of 10, and ends with a verdict:

    VERDICT: PASS
    VERDICT: GATING_REQUIRED

## 1. Run it

**Interactive (inside Claude Code, from the repo folder):**

    claude
    /review-scorecard              # current branch vs default branch (or uncommitted changes)
    /review-scorecard 12           # GitHub PR #12
    /review-scorecard feature/x    # a branch
    /review-scorecard --staged     # staged changes, before you commit
    /review-scorecard high 12      # PR #12 with deeper /code-review (low|medium|high|xhigh|max)

**Headless (saves the report; exit with the verdict for CI):**

    claude -p "/review-scorecard 12" --model haiku --max-turns 60 \
      --allowedTools "Skill" "Read" "Grep" "Glob" "Write" \
        "Bash(git diff:*)" "Bash(git log:*)" "Bash(git symbolic-ref:*)" "Bash(git rev-parse:*)" \
        "Bash(gh pr diff:*)" "Bash(gh pr view:*)" \
        "Bash(node --check:*)" "Bash(python3:*)" "Bash(bash -n:*)" \
      > scorecard.md

Model: `haiku` is fastest (about 5 min on a 2,000-line PR); `opus` is deepest (15+ min). Use the same model every time to compare scores.

**Requirements:** Claude Code signed in; `gh` installed and signed in (`gh auth login`) for PR numbers.

## 2. Add extra review guidance (`REVIEW.md`)

Put a `REVIEW.md` in the repo root (or in a subfolder for that area). Start from `REVIEW.md.example` in this folder:

    cp .claude/skills/review-scorecard/REVIEW.md.example REVIEW.md

The skill reads it and applies it on every review:
- **Always check:** rules to enforce on every diff.
- **Skip:** paths to ignore (for example generated files).
- **Nits:** cap on Low-severity issues.
- **Gate:** thresholds for the verdict (see section 3).

Commit `REVIEW.md` like any other file, so the whole team uses the same rules.

## 3. Set the gating rules

The verdict is GATING_REQUIRED if any of these fire. Rules 1–3 always apply:

1. Any High-severity issue.
2. A changed file fails its syntax check.
3. A secret appears in added lines.
4. Security, Bugs or Compliance scores below 6.
5. Overall score below 7.0.

To change rules 4 and 5, add a `## Gate` section to `REVIEW.md`:

    ## Gate
    - Security, Bugs, Compliance minimum: 7
    - Overall minimum: 8.0

Rules 1–3 cannot be configured away. A `## Gate` section replaces rules 4 and 5.

### Or keep rules and the gate in separate files

Copy the two templates into the repo, edit them, and pass them with flags:

    mkdir -p .review
    cp .claude/skills/review-scorecard/templates/*.md .review/

    /review-scorecard 12 --rules .review/custom-rules.md --gate .review/gate-rules.md
    claude -p "/review-scorecard 12 --rules .review/custom-rules.md --gate .review/gate-rules.md" ...   # headless

- `--rules <file>` is treated like a `REVIEW.md`; where they conflict, the file wins.
- `--gate <file>` sets the thresholds. The template's example: PASS only if every category is 8/10 or higher.
- Where the gate comes from, in order: the `--gate` file, then a `## Gate` section in the `--rules` file, then one in `REVIEW.md`, then rules 4 and 5 above.
- If a file you name is missing, the review stops ("Gate file not found") instead of quietly using the defaults.
- The report names the gate it used, for example `Gate: .review/gate-rules.md`.

## 4. Use the verdict in CI

    tail -n 1 scorecard.md | grep -qx "VERDICT: PASS" || { echo "Review gate: GATING_REQUIRED"; exit 1; }

A failed or cut-off run has no verdict line, so this fails the job too.

## 5. See what happens inside a run

- **Live, step by step:** add `--output-format stream-json --verbose` and redirect to `run.jsonl`. Every tool call, the `/code-review` hand-off, and the final cost and token totals come out as JSON lines while it runs.
- **Debug log:** add `--debug-file debug.log` for Claude Code's internal log (hooks, MCP, permissions, API retries). Narrow it with `--debug=hooks,mcp`.
- **After the fact:** every run is saved as `~/.claude/projects/<repo-path-with-dashes>/<session-id>.jsonl`. `/code-review` runs as a forked subagent, logged separately under `<session-id>/subagents/agent-*.jsonl`, with a `.meta.json` giving its type, depth and model. Large tool outputs are in `<session-id>/tool-results/`.
- To find the newest run: `ls -t ~/.claude/projects/<repo-path-with-dashes>/*.jsonl | head -1`.

## Files in this folder

- `SKILL.md`: the skill itself. Do not edit it per repo; use `REVIEW.md` instead.
- `REVIEW.md.example`: a starting template for repo rules and gate settings.
- `templates/custom-rules.md`, `templates/gate-rules.md`: templates for the `--rules` and `--gate` files.
- `runbook.html`: the illustrated guide, with example runs and results (open it in a browser).
- `README.md`: this guide.
