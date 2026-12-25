# Sentinel — Dependency Graph & Blast-Radius Analyzer

**Static Code Intelligence · AST Dependency Graph · Blast-Radius Impact Analysis · Git Diff Audit · Claude Code / Cursor / Codex Skill**

**[Live Web Demo](https://sentinel-teal-two.vercel.app/)**

Sentinel scans Python, JavaScript, and TypeScript codebases using pure-Python AST parsing (standard library only, zero external database or API keys) to map internal imports, trace how a change ripples upstream (**blast radius**), and export a self-contained single-file interactive HTML graph. It also ships a coding-agent skill for Claude Code, Cursor, and Codex in [`.claude/skills/sentinel/SKILL.md`](.claude/skills/sentinel/SKILL.md).

![Sentinel interactive dependency graph and blast-radius preview](docs/sentinel_preview.png)

---

## Why build it

When refactoring a shared file (`src/types.py`, `src/schema.py`), coding agents and grep only show direct imports unless you inspect multiple hops manually. Sentinel parses static imports into an in-memory directed graph and runs reverse-BFS reachability to list every upstream file and path to app entrypoints.

---

## Quickstart

Python 3.10+, standard library only (no `pip install` needed to run the CLI):

```bash
git clone https://github.com/ManojDevarajulu/Sentinel.git
cd Sentinel

# 1. Scan a repo and write a standalone interactive HTML viewer
python sentinel.py scan . --out architecture.html --open

# 2. Check the upstream blast radius of modifying a file (human-readable or JSON)
python sentinel.py blast-radius --changed src/types.py --out blast.html
python sentinel.py blast-radius --changed src/types.py --json

# 3. Audit current git diff against origin/main
python sentinel.py git-diff --base origin/main --out pr_audit.html

# 4. Serve the interactive graph locally on port 7331
python sentinel.py serve .
```

You can also install it with `pip install .` to use the `sentinel` entrypoint directly.

---

## How it works

1. **AST & import resolution (`src/ast_extractor.py`):** Uses Python's `ast.parse` for `.py` files and ESM/CJS/dynamic-import parsing + `tsconfig.json` `@/*` alias resolution for `.js`/`.ts` files (ignoring comments and strings).
2. **In-memory graph (`src/graph_engine.py`):** Builds forward/reverse adjacency lists, detects cycles, flags top imported bottlenecks, and computes reverse-BFS blast radius (`CRITICAL` / `WARNING` / `SAFE`).
3. **Standalone HTML export (`src/viewer_generator.py`):** Outputs a zero-CDN single-file interactive viewer (pan/zoom, search, upstream blast glow, downstream dependencies, Mermaid copy).
4. **Claude Code skill (`.claude/skills/sentinel/SKILL.md`):** Lets an agent call `python sentinel.py blast-radius --changed <file> --json` before modifying shared code.

---

## Measured benchmark (`python eval_benchmark.py`)

Evaluated locally on consumer Windows hardware across sibling multi-file repositories and a synthetic monorepo fixture:

| Repository | Files | Import edges | Target file | Blast radius | Scan + BFS |
|---|---:|---:|---|---:|---:|
| Sentinel Core | 18 | 12 | `src/types.py` | 7 upstream files | 202.5 ms |
| Intake AI | 19 | 32 | `src/schema.py` | 13 upstream files | 168.7 ms |
| Ledger AI | 20 | 27 | Full repo scan | — | 193.4 ms |
| Synthetic Monorepo | 72 | 90 | `packages/db/src/schema.py` | 72 upstream files | 329.1 ms |

---

## Tests

```bash
python -m unittest discover -s tests -v
```

Covers Python AST extraction, JS/TS alias resolution, reverse-BFS critical paths, cycle detection, ignore/export rules, CLI JSON output, and HTML viewer generation (`8/8` passing).

## Known limits

1. Dynamic computed imports (e.g. `import(variablePath)`) cannot be resolved statically without runtime execution.
2. External packages (`node_modules`, Python stdlib/site-packages) are treated as external boundaries rather than traversed.
3. Monorepo workspace cross-package links require explicit `tsconfig.json` `paths` mappings.

## License

MIT — see [LICENSE](LICENSE).
