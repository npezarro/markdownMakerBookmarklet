# Agent Bootstrap

On session start, read and apply the global rules from the local clone:

```bash
AG="$HOME/repos/agentGuidance"; [ -d "$AG" ] || AG="$HOME/agentGuidance"; cat "$AG/agent.md"
```

If the clone is missing, continue with the fallback rules below. Do not block on
this. The source repo is private, so an unauthenticated fetch returns 404; the
public mirror is github.com/npezarro/openAgentGuidance (infrastructure-specific
guidance excluded).

Also load any sub-guidance relevant to the current task:
- `guidance/testing.md` — when writing or running tests
- `guidance/debugging.md` — when diagnosing issues
- `guidance/code-review.md` — before committing or opening PRs
- `guidance/dependencies.md` — when adding or updating packages

## Fallback Rules (applied if remote fetch fails)

If you cannot fetch `agent.md` from the remote, apply these core rules:

1. **Plan before coding.** Outline approach, confirm before implementing.
2. **Never commit to `main`.** Use assigned branch or create `claude/<task>`.
3. **Run `npm run build` before every commit.** Never commit broken code.
4. **No secrets in commits.** No `.env`, API keys, tokens, or passwords.
5. **Update `context.md` before every push.** Next agent depends on it.
6. **Ask, don't guess.** Stop and clarify ambiguous requirements.
7. **Batch large tasks.** Commit every 5-10 items. Don't risk losing work.
8. **Match existing patterns.** Read the codebase before writing new code.
9. **Diagnose before retrying.** Understand failures, don't loop blindly.
10. **Dry-run destructive commands.** Use `--dry-run` when available.

For the full ruleset, see `agent.md` in this repository.

## Testing

- Framework: Vitest with jsdom environment
- Run tests: `npm test` (single run)
- Linting: ESLint v9 flat config (`eslint.config.js`), run `npm run lint`
- CI: GitHub Actions (`.github/workflows/test.yml`) runs lint + test on push/PR to `main` (Node 22)
- **Keep `package-lock.json` committed** (not in `.gitignore`). GitHub Actions `cache: npm` + `npm ci` require the lockfile; without it CI fails to install.
- **Avoid single-quoted `**` test globs** in CI (e.g. `'test/**/*.test.js'`). `globstar` is off by default on GitHub Actions, so the literal pattern is passed through and tests get silently skipped. Use a flat glob or let Vitest discover tests via config.

### Test Practice

From `agentGuidance/guidance/testing.md` (applies because this repo has a real suite in `core.test.js`):

- **Bug fixes get a regression test.** Write a test that fails without the fix and passes with it (e.g. the DOM shape that `walkNode`, `redactHtml`, or `cleanMarkdown` mishandled), so the *class* of bug can't return. The fix goes in `core.js`; the test goes in the suite.
- **Don't write speculative tests.** Cover the happy path plus real edge cases — empty/whitespace nodes, null/undefined, and the length boundaries (`MAX_MARKDOWN_LENGTH`, `MAX_HTML_LENGTH`, `MAX_ELEMENTS`) — for functions with actual logic. Skip trivial wrappers and third-party behavior (jsdom, terser).
- **Mock at boundaries, never the unit under test.** Stub the DOM/environment, not the exported function being exercised; if a test needs to stub the function it is testing, refactor the function instead.

## Markdown Output: Code Fences Must Outgrow Their Content

Applies to the `PRE` and `CODE` cases in `walkNode` (`core.js`) and the matching cases in `combined-clipper.src.js`. Both currently use fixed-length backtick markers around arbitrary page text.

- **Size the fence from the content.** Markdown closes a code span at the first backtick run of the same length, and a fenced block at the first line holding a run at least as long as the opening one. A captured page that shows markdown or shell code therefore ends its code early, and the rest of the page is parsed wrongly. Use one backtick more than the longest run inside the text (minimum 1 for inline code, 3 for blocks).
- **Pad inline code with one space on each side** when the text starts or ends with a backtick, and turn line breaks inside it into spaces.
- **Test with content that contains backticks** (an inline single backtick, and a `<pre>` holding a triple-backtick block), and check the result with a real markdown parser rather than by eye. Apply the fix to both files and rebuild, because the shipped bookmarklet is built from `combined-clipper.src.js`, not `core.js`.
