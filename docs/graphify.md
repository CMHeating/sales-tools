# graphify

This repo has a local knowledge graph (god nodes, community structure, cross-file
relationships) in **`graphify-out/` at the repo root**. The directory is gitignored: the
graph is rebuilt on each machine, never committed, and it is **not** registered in
graphify's global graph (`graphify global list` is empty here — an older version of this
section described a `~/dev/graphs/hca` registration that does not exist).

**How it is built — no LLM, no data leaves the machine:**

```bash
graphify update . --no-cluster      # tree-sitter AST re-extraction of code + markdown headings
graphify cluster-only . --no-label  # louvain communities + GRAPH_REPORT.md; placeholder names
```

On the Mac Mini a local `post-commit` hook (`.git/hooks/post-commit`, not part of the tree)
runs exactly that pair, detached, after every commit, so `graphify-out/` tracks `HEAD`
(`built_at_commit` in `graph.json` says which commit it was built from). Opt out of one
rebuild with `GRAPHIFY_SKIP_HOOK=1 git commit …`; the log is `graphify-out/hook.log`.
`graphify extract . --code-only` is also valid and also LLM-free, but it indexes code only
(no markdown), so it yields a much smaller graph than `update`. `graphify analyze` does not
exist. Anything that *names* communities (`label`, `cluster-only` without `--no-label`,
`extract` without `--code-only`, plain `update` when an API key is set) sends content to a
model — do not run those here without saying so.

**Coverage caveat — the graph's blind spot is most of the logic.** The AST extractor does
not parse the inline `<script>` blocks inside the ~68 self-contained HTML tools, and it does
not classify `.gs` (Apps Script) files at all. Measured 2026-08-30: inline `<script>` is
~24,900 lines (60% of the repo's logic), `apps-script/*.gs` ~15,400 lines (37%), and the
extracted code — `.js`/`.mjs`/`.py`/`.sh` under `scripts/`, `plugins/`, `.claude/` — ~1,350
lines (3%). **About 97% of the real logic is not in the graph.** Operationally: **an empty or
"clean" `graphify affected` result is NOT proof that nothing else touches a thing** — it only
means nothing in the 3% does. Before changing anything an HTML tool or a `.gs` backend reads
(a Firebase path, an Apps Script endpoint, a field name, a points formula), grep the `*.html`
and `apps-script/*.gs` files directly and say that you did.

Rules:
- First check the CLI is available: `command -v graphify`. Remote/web sessions usually don't
  have it — fall back to normal search and say so, rather than reporting the graph as missing.
  (`.claude/hooks/session-start.sh` can install it on the web when `GRAPHIFY_INSTALL` is set.)
- When it is available and `graphify-out/graph.json` exists, for questions about the docs and
  build tooling run `graphify query "<question>"` first; use `graphify path "<A>" "<B>"` for
  relationships, `graphify explain "<concept>"` for one node and its neighbours, and
  `graphify affected "<X>"` for what depends on X. These return a scoped subgraph, usually
  much smaller than the full report or raw grep output.
- `graphify-out/GRAPH_REPORT.md` is the architecture summary; read it only for a broad review
  or when query/path/explain don't surface enough. A copy at the repo root is a one-off
  convenience and is not refreshed by the hook.
- If the graph is missing or stale (`built_at_commit` ≠ `git rev-parse HEAD`), run the two
  commands above from the repo root.
