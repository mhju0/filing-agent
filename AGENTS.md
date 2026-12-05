# filing-agent
Local conversational filing-analysis app (Korean/English follow-ups, annual comparisons, saved investigations) plus a deployed static replay at filing-agent.vercel.app. Phase: maintenance; read `docs/MAINTENANCE.md` before proposing new work. Partner project: Filing Digest (inspect read-only; keep changes within filing-agent).

Execution: CLOUD-OK
UI checks in the cloud: headless Playwright against a dev server inside the VM, or the PR preview URL; never the owner's Chrome.

## Layout
- `slice/`: local app (Python backend, `slice/web` React/Vite frontend, `slice/tests`, `slice/replay*` static replay)
- `bench/`: model benchmark and evaluation harness
- `release/`: publication checks, deploy and source bundle
- `evals/`, `verification/`, `design/`: evidence and design artifacts
- `docs/`: guides, `docs/adr/` decisions, `docs/agents/` tracker/labels/domain notes
- `CONTEXT.md`: domain context; `DESIGN.md`: visual direction

## Commands
- Python: `python3 -m unittest discover -s <release/tests|bench/tests|slice/tests>`; publication check `python3 release/check_publication.py`
- Web: `npm test` and `npm run build` in `slice/web` (deps via `npm ci`, set up by CI)
- Run locally and the Ollama/PostgreSQL setup: `slice/README.md`

## Verify
`scripts/check.sh` (full) and `scripts/check.sh --fast` (no simulator, no e2e, no PostgreSQL); ends with `GATE: PASS`.
Full run needs a disposable PostgreSQL on 127.0.0.1:55439 (db `filing_agent_slice`); set `SLICE_DB_OK=1` to confirm. Never point it at a personal server. CI sets `CI=true` and starts the service.
Browser/e2e checks: headless Playwright via `~/.agents/bin/heavy browser -- <cmd>`.

## Gotchas
- Maintenance scope: reproducible defects, security, doc inaccuracies, broken links. Features, new filing coverage and hosted operation need an explicit owner decision. Do not upgrade the qualified model or runtime silently.
- The model interprets intent only; code chooses evidence, calculates with Decimal and renders financial answers.
- Private planning stays local and ignored. `.memory/` is private and git-ignored: read `.memory/README.md` at session start; update `.memory/handoff.md` before ending a session that changed something. Product and engineering decisions go in `docs/adr/`; owner preferences about agent work go in `.memory/decisions.md`.
- Specs and tickets live in GitHub Issues; read `docs/agents/issue-tracker.md` and `docs/agents/triage-labels.md` before tracker or label work, `docs/agents/domain.md` before domain design.
- antislop: apply the `antislop` skill (`~/.agents/skills/antislop/SKILL.md`) before writing product copy, code comments or UI. Mode DURING is owner-approved. Read `DESIGN.md` before UI work; if direction is missing, ask the owner.

## Docs
- `README.md`, `docs/README.md` (index), `docs/MAINTENANCE.md`, `slice/README.md`
