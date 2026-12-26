# Working on Discombobulator

Fast, keyboard-first photo culling for Fujifilm RAF + JPG on Windows, with an iPhone companion over
Tailscale. `SPEC.md` is the source of truth for behavior. Read it before changing anything user-facing.

## Repository rules

- Everything in English: code, commits, docs, issues.
- Zero comments in code. Names and structure carry the meaning. This covers Rust, TypeScript, Svelte
  and CSS, and is enforced by `cargo xtask check-comments` and the ESLint `local/no-comments` rule.
- Every merge to `main` goes through a pull request. Commits follow Conventional Commits
  (`feat:`, `fix:`, `chore:`, `docs:`, `ci:`, `refactor:`, `test:`, `perf:`), because release-please
  builds the changelog and the version from them.
- Two subagents review every PR before merge:
  - `code-reviewer` (`.claude/agents/code-reviewer.md`): correctness, simplicity, idiomatic Rust/Svelte,
    tests, adherence to SPEC.md and these rules.
  - `security-reviewer` (`.claude/agents/security-reviewer.md`): file system safety (never delete, path
    traversal, symlinks), network exposure (localhost + tailnet only), input parsing (RAF/XMP/EXIF),
    dependency risk.
- CI runs both reviews plus `cargo fmt --check`, `cargo clippy -D warnings`, `cargo test`, `cargo deny`,
  `cargo audit`, and frontend lint, typecheck and tests. Branch protection on `main` requires all of them.
- Keyboard first: every desktop option or toggle has a remappable shortcut, shown next to its control
  and listed in the `?` help. No two actions share a default key (enforced by a test in
  `web/src/lib/keymap.test.ts`).
- More rules may be added by the owner later.

## Follow-ups and findings go in their own issues

Anything left for later gets its own GitHub issue before the work is reported as done: a known gap, a
limitation, a bug noticed along the way, an open question, a review finding not fixed in the PR. One
issue per finding, saying where it was found, what happens and the fix or the options. Attach it as a
sub-issue of the issue it comes from. A PR that finishes an issue says `Closes #N`.

## Layout

| Path | What |
|---|---|
| `crates/core` | Scan, RAF/EXIF/XMP parsing, cache, SQLite, grouping, duplicates, apply |
| `crates/server` | axum HTTP API + embedded Svelte app, binary `discombobulator` |
| `crates/desktop` | Tauri shell that runs the server in-process and opens its page |
| `crates/xtask` | Repository checks, e.g. `cargo xtask check-comments` |
| `web` | Svelte + TypeScript app, desktop shell (Stacks) and phone shell (Swipe) |

## Commands

```sh
npm --prefix web ci && npm --prefix web run build
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
npm --prefix web run lint && npm --prefix web run check && npm --prefix web test
cargo xtask check-comments
cargo run -p discombobulator-server -- serve
cargo run -p discombobulator-server --release -- bench <folder>
```

Building `crates/desktop` on Linux needs `libwebkit2gtk-4.1-dev`, `libayatana-appindicator3-dev`,
`librsvg2-dev` and `libxdo-dev`.

<!-- working-rules:start — copied from the central working-rules.md by sync-rules.sh; edit the source, not this block -->
# Working rules

## Existing code
- Never remove, disable, comment out, bypass or limit existing code or behavior without asking me first and getting a clear yes.
- This includes tests, lint and CI config, data, and features you think are risky or against some rule.
- If I explicitly asked for a removal or refactor, that counts as a yes for that code only.

## Constraints
- Only follow constraints I actually stated, at the scope I gave them. A remark made in passing is not a permanent or project-wide rule.
- If you're not sure a constraint applies, ask.
- Don't invent rules for yourself. Propose them and wait for my yes before writing them in CLAUDE.md, memory, plans or code comments.

## Disagreement
- If you object to something or see a risk, stop and tell me. Never work around it silently.

## End of each task
- List anything you removed, disabled, limited, filtered or skipped, and why. If there was nothing, say "none".
- If a constraint caused it, quote where I stated it.

## Rule cleanup
- When I say "clean up rules", list every rule you wrote that I didn't ask for in CLAUDE.md, memory files, plans and code comments. Show the file, the exact text and why you added it.
- Don't delete any of them until I tell you which ones to remove.
<!-- working-rules:end -->
