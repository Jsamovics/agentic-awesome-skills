# Copilot Instructions

Also read the root `AGENTS.md` (authoritative for maintainer workflow) and `CONTRIBUTING.md`.

## Architecture

This repo publishes an installable library of agent skills (~3.8k) plus plugin bundles and a catalog web app.

- `skills/<skill-id>/SKILL.md` — **canonical source** (lowercase-hyphenated IDs; optional LICENSE/reference/asset files). Start from `docs/contributors/skill-template.md`: frontmatter, `## When to Use`, examples, limitations.
- `plugins/` — generated mirrors/bundles (`agentic-awesome-skills`, `agentic-awesome-skills-claude`, `aasb-*`, `agentic-bundle-*`). Don't hand-edit; check whether canonical skill changes require mirror sync.
- Generated registry artifacts: `CATALOG.md`, `skills_index.json`, `data/catalog.json`, etc. Not every file in `data/` is generated — `tools/scripts/generated_files.js` / `tools/config/generated-files.json` give the exact classification. Source PRs must not include generated files (CI enforces this).
- `tools/scripts/` — Node and Python maintenance tooling (Python is invoked via `tools/scripts/run-python.js`, which honors `ANTIGRAVITY_PYTHON`); `tools/scripts/tests/` holds both Node (`*.test.js`) and Python `unittest` (`test_*.py`) tests. Policy/budget configs live in `tools/config/`.
- `apps/web-app/` — Vite/React catalog app with its own `package.json` (vitest).
- Docs: `docs/`, localized `docs_zh-CN/` and `docs/vietnamese/`; maintainer procedures in `docs/maintainers/`.

## Commands

Requirements: Node 22+, Python 3 with PyYAML (`tools/requirements.txt`). Install with `npm ci --ignore-scripts`; Python tests that validate schemas need root `ajv` from that install.

```bash
npm run validate              # skill frontmatter/sections/schema
npm run validate:references
npm run security:docs
npm run test                  # full script suite (tools/scripts/tests/run-test-suite.js); --local / --network variants: test:local, test:network
npm run build                 # = chain: validate + regenerate indexes/catalog
npm run app:install && npm run app:test   # web app tests; app:dev, app:build
npm run pr:preflight -- --contributor --base upstream/main --head HEAD   # external contributions
npm run pr:preflight -- --base origin/main --head HEAD                   # maintainer topic PRs (clean committed head)
```

Single tests:

```bash
node tools/scripts/tests/<name>.test.js          # or: node --test tools/scripts/tests/aas_v1_*.test.js
python3 -m unittest tools/scripts/tests/test_<name>.py
cd apps/web-app && npx vitest --run <file>
```

## Conventions

- Commit subjects are conventional (`feat:`, `fix:`, `docs:`, `chore:`); PRs use `.github/PULL_REQUEST_TEMPLATE.md`. PRs changing `skills/**` must fill the three evidence sections (Change evidence, Validation evidence, Source and operational boundaries); `pr-policy` fails without them.
- Original skills use `source: self` and `source_type: self`; imports identify their source and preserve upstream notices/licenses.
- Any `SKILL.md` or bundle-file change: run `validate`, `validate:references`, `security:docs` and relevant tests, and review safety, provenance, declared risk and limitations of every bundled file.
- Respect deeper `AGENTS.md` files inside skill subtrees.
- `main` is PR-only. Maintainer sweeps, merges and releases must follow the `antigravity-maintainer-batch-release` skill (`skills/antigravity-maintainer-batch-release/SKILL.md`) and `.github/MAINTENANCE.md`; merge with `npm run merge:batch`, release with the scripted `release:prepare`/`release:publish` flow — never hand-edit version surfaces.
- Re-read `AGENTS.md`/`package.json` on the actual task base; don't run commands absent from it.
