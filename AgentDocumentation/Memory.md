# retrosix-resources project memory

Long-term, curated memory for the retrosix-resources project: decisions, context, and progress that must survive across sessions. Keep it tight — it's read every session. Append entries to the Log; update in place when something changes. Per-session reflections live in `Sessions/`, not here. The universal cross-project log lives in the global `AgentDocumentationGlobal/Memory.md`.

## Format

```
### YYYY-MM-DD: Short title

Category: Decision | Context | System change

[1 to 3 sentences.]
```

## Log

### 2026-05-28: AgentDocumentation layout adopted

Category: System change

This project had no agent docs at the root. Created the standard `AgentDocumentation/` folder (`Project.md` + `Memory.md` + `Sessions/`) as part of a repo-wide cleanup.

### 2026-12-06: Project wellness pass completed

Category: Decision

Adopted `AgentDocumentation/Decisions/` (house-rules `locks` and `commentBan` explicitly set to `false` for this hardware-resources/tutorial repo; 511 legacy naming findings kept baselined), refreshed `Project.md` and `Glossary.md`, hardened `GuardChecks.json` test setup, and verified `DemoRun.md` live.
