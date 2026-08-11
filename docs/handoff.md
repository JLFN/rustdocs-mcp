---
project: rustdocs-mcp-rs
plan_start_commit: c97dda4
last_updated_commit: c97dda4
branch: main
remote: https://github.com/JLFN/rustdocs-mcp.git
handoff_written_at_context_usage: ~5% (fresh session; signals.json not reliably written)
handoff_written_at: 2026-08-11T22:50:23+02:00
session_id: 019ff28c-9a8f-72c2-8f59-55e0a2e2f008 (parent orchestrator session)
---

# Handoff + executable plan — rustdocs-mcp (2026-08-11)

## 0. Rules for writing THIS document (read before editing, not just before reading)

- Only write or replace this file at a clean, verified, committed, pushed boundary. Never checkpoint mid-work.
- Start drafting once context usage crosses ~25%. Finalize and commit before 40% — do not wait for the threshold to begin writing. The writing is a summarization task and degrades like any other task under context pressure. Treat 25-35 as the drafting target and 40 as the hard cap.
- Every claim in "Current state" (section 2) must be re-verified by running the relevant command in this session, not copied or paraphrased from the previous handoff. If you cannot re-run it, mark it unverified rather than asserting it.
- Hard caps: "Current state" max 15 lines. "Guardrails and open items" max 15 lines. "Next unit plan" has no cap — it is the actual work spec. If a section would exceed its cap, cut detail; do not compress into denser prose (denser prose is where drift hides).
- Do NOT: replay prior units' logs (git log is the record), re-explain global rules already in ~/.opengrok/AGENTS.md, restate anything the staleness check in section 6 already covers, or record acceptance evidence you did not personally observe this session.
- The handoff-hooks binary (~/.opengrok/hooks/bin/handoff-hooks, the handoff automation registered 2026-08-11) scaffolds the frontmatter at SessionEnd/PreCompact, refreshes the progress/staleness readout at SessionStart, and warns when a unit's final commit lacks the "Unit: N complete" trailer. It is passive and fails open; keep the document in the template shape so the automation can manage it.

## 1. Session protocol (global rule 9)

This project is a sequence of units; each unit ends with a verified, pushed commit set. On completing a unit: do not stop at the boundary. Begin drafting the next unit's plan text (section 3) once usage crosses ~30%; the 40% mark is when you cut over, not when you start writing.

1. Context usage: the /context gauge is the authority. If signals.json exists, read contextTokensUsed / contextWindowTokens from the newest session dir (~/.opengrok/sessions/<percent-encoded-cwd>/<session-id>/); otherwise use the gauge.
2. If usage < 40%: continue immediately — write the next unit's plan into section 3 below, execute it, verify, commit, push, re-check usage, repeat.
3. At the ~40% threshold: do not pause or ask. Finish the write-up of this handoff (started per section 0's drafting rule), then launch a fresh session via ~/.local/bin/open-grok-handoff.

Standing rules currently in effect:
- Backup (global rule 7, yolo mode): runs at commit time whenever a commit changes open-grok config. No confirmation asked.
- Graphify rebuild (rule 12): at commit time.
- repo-rag reindex (rule 11, 2026-08-11): on demand only — no commit-time step; rebuild only when search must reflect new code.

## 2. Current state (2026-08-11 — COMPLETE, verified)

- What the repo is: an MCP server (crate rustdocs-mcp 0.1.1, edition 2021, rust-version 1.88, dual MIT OR Apache-2.0) that answers questions about published Rust crates from structured data — the crates.io HTTP API (search, metadata, versions, dependencies) and docs.rs rustdoc JSON (items, signatures, docs, source spans, raw .crate archive source). rmcp stdio transport, in-memory per-crate@version caching, no HTML scraping. 11 tools (rustdocs_search_crates ... rustdocs_get_source).
- Git facts, verified this session (git branch/remote/log/status): branch main; remote origin = https://github.com/JLFN/rustdocs-mcp.git; HEAD c97dda4 (docs(skills): list repo-docs in rustdocs related skills, 2026-08-05); 10 commits total; working tree clean; no AGENTS.md in the repo root.
- Newest unit outcome (from git log; the release commits are 2026-08-05): 0.1.1 release prep (88aeba2 version bump, 7ffce9f Cargo.lock) and skill/docs polish — related-skills routing restored (e7e27ee), repo-docs listed (c97dda4), README badge/example/metadata fixes. Whether 0.1.1 is actually published on crates.io was NOT verified this session.
- The rustdocs MCP server is connected and serving in current sessions (11 tools) from the registered binary; environment facts in section 4.

## 3. Next unit plan — no active plan documented (2026-08-11)

Status: none. This handoff was created fresh (2026-08-11) with no prior plan material; nothing is in flight.

- No active plan is documented anywhere: no docs/ directory, no handoff or plan files exist in the repo or at /data/<basename>-handoff.md / -plan.md, and git log shows only release-prep and docs/skill polish since the initial feat commit a591b24.
- Derive the next unit from git log and open issues; do not invent work. The README "Known limitations" section is the only documented candidate area: docs.rs builds rustdoc JSON from recent nightly rustdoc only, so old docs.rs builds 404 on the json.zst endpoint or carry an older JSON format the server rejects with a clear error.
- Trailer convention: each unit's final commit carries the trailer "Unit: N complete" as its last body line, so a fresh session can reconstruct unit boundaries with git log --grep instead of reading diffs.

## 4. Project facts a fresh session cannot re-derive

- Naming mismatch: the local folder is /data/rustdocs-mcp-rs but the GitHub remote repo and the crate are both named rustdocs-mcp (binary rustdocs-mcp). Do not go looking for a /data/rustdocs-mcp folder.
- What exists: bin/rustdocs-mcp = the canonical-builder release deliverable (built 2026-08-05, ~7.2 MB); src/ = main.rs, crates_io.rs, docs_rs.rs, rustdoc.rs; skills/rustdocs/SKILL.md (the Open Grok rustdocs skill shipped in the repo).
- Installed / registered: ~/.local/bin/rustdocs-mcp is the same 0.1.1 build (2026-08-05); registered in ~/.opengrok/config.toml as [mcp_servers.rustdocs] command = "rustdocs-mcp", enabled = true; the skill is synced to ~/.opengrok/skills/rustdocs/SKILL.md. The running rustdocs MCP server keeps its startup binary inode until restarted.
- No docs/ directory existed before this file; this handoff is the first documentation artifact beyond the README and the skill.

## 5. Guardrails and open items

- Global rules in effect (from ~/.opengrok/AGENTS.md): yolo mode, no pause-and-ask (rules 6/7/8/9/10); canonical builder for deliverables, target/ removed (5); OSV scan before push (10); graphify rebuild at commit time (12); repo-rag on demand (11); never publish private repos, visibility check (gh repo view) before any remote action (6); no emojis / plain text / conventional commits with QA bodies (1-3); web fetch fallback chain with rustwright (4); browser automation only via MCP servers (8); FreeCAD GUI worker liveness — verify via the bridge listener and ps state, never SIGKILL (13).
- Project-specific guardrails: none beyond the crate's own README conventions (no project AGENTS.md exists in this repo; dual MIT OR Apache-2.0 licensing).
- OPEN items: none known. Re-run the OSV scan (osv__osv_map_dependencies) before any push, since the lockfile is unchanged since the 0.1.1 release; crates.io publication state of 0.1.1 is unverified.

## 6. Progress and staleness check (run this first, every session)

Progress meter (how far through the plan we are — the diff you run after a crash or stop):
    cd /data/rustdocs-mcp-rs
    git log --oneline c97dda4..HEAD
    git diff --stat c97dda4..HEAD
    git log --grep "Unit: .* complete" c97dda4..HEAD
The diff shows what changed; the grep lists completed unit boundaries without reading diffs (each unit's final commit carries the "Unit: N complete" trailer, per section 3). Trust git over the plan headings: continue with the first unit whose work is NOT in the diff.

Staleness check (does this handoff predate newer work):
    cd /data/rustdocs-mcp-rs && git log --oneline c97dda4..HEAD
- Any output means this handoff predates newer commits. Read the log and diffs before trusting sections 2-5. Update last_updated_commit in the frontmatter when done.
- Branch or remote in the frontmatter differs from the actual repo: stop and reconcile before continuing; do not proceed on a guess.

This document is COMPLETE and self-contained: a new session can execute the project end to end from this file alone. It carries the plan ahead, the facts git cannot provide, and the guardrails. History is deliberately absent — git log and the project memory entry are the historical record, and the git diff from plan_start_commit is the progress meter.
