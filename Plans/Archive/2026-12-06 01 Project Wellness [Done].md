# Project Wellness
Status: DONE
Priority: 1/5
Plan type: non-code
Plan style: solo
Plan rigour: light
Readiness review findings for retrosix-resources on 2026-12-05: house-rules decisions, stale project knowledge, broken Project.md reference, baselined naming backlog, and test/demo-run hygiene.
## The plan
Project wellness review on 2026-12-05 found the repo's core groundwork, security push gates, dependency audit, and doc-reference checks in good order: `guard repo groundwork .` passes, `guard repo checks-audit .` passes, `guard docs symbols .`, `guard docs plan-refs .`, and `guard docs drift .` pass, and `guard security tracked-secrets .`, `guard security web-exposure .`, and `guard deps audit .` all pass.

Five readiness gaps remain and are captured below for Luke to decide and schedule:
1. Three `UNDECIDED` house rules (`locks`, `comments`, `project` / `AgentDocumentation/Decisions/`).
2. Stale and drifted `AgentDocumentation/Project.md` (broken link to missing `AgentDocumentation/Overview.md`, omitted top-level folders, outdated stub note in `Memory.md`).
3. Stale `AgentDocumentation/Glossary.md` (last updated 163 days before the newest commit; missing newer repo areas and a possible KiCad/Altium typo on `OuterJob`).
4. 511 baselined naming findings (`guard repo naming .`) — mostly GBDK examples (460) and public hardware scan assets (45), plus 6 files/dirs in `PC Engine GT/PCE PCB Viewer/` — needing Luke's decision on keeping baselined vs targeted renames.
5. Unverified `AgentDocumentation/DemoRun.md` and a `GuardChecks.json` test command that fails when `node_modules` is absent.

## Tasks
- [x] 1. Decide the three UNDECIDED house rules (locks, comments, project / AgentDocumentation/Decisions/) with Luke and record each choice in AgentDocumentation/GuardChecks.json or by creating AgentDocumentation/Decisions/. [risk: low]
    - Done when: `guard repo house-rules .` reports zero UNDECIDED columns
    - Evidence (2026-12-06): $ guard repo house-rules . → exit code 0 [1 repo(s); 0 with at least one UNDECIDED rule. A commit in such a repo prints one warning naming the line that turns each on or records a no.] · Set locks.enabled=false and commentBan.enabled=false in GuardChecks.json and added Decision 0001; guard repo house-rules . reports 0 UNDECIDED (locks: no, comments: no, standards: n/a, glossary: on, project: on)
- [x] 2. Refresh stale AgentDocumentation/Project.md (using the project-brief skill or Luke-confirmed edits): remove the broken reference to missing AgentDocumentation/Overview.md, list all current top-level folders (GBA Cartridge RePCB (AGB-E05-01)/, Game Boy/, Game Boy Advance SP/, Game Boy Color/, Game Development/, Scripts/), and update the obsolete stub note in AgentDocumentation/Memory.md. [risk: low]
    - Done when: `guard docs project-knowledge .` no longer marks AgentDocumentation/Project.md STALE and Project.md has no broken Overview.md link
    - Evidence (2026-12-06): $ guard docs project-knowledge . → exit code 0 [PASS  docs project-knowledge — AgentDocumentation/Project.md: present, 2270 bytes, 45 seconds ago, lint n/a; AgentDocumentation/Glossary.md: present, 6808 bytes…] · Refreshed AgentDocumentation/Project.md (removed Overview.md link, listed all 11 top-level folders) and AgentDocumentation/Memory.md; commit 947acf6b51e7; guard docs project-knowledge . reports PASS with Project.md fresh
- [x] 3. Refresh stale AgentDocumentation/Glossary.md (using the project-glossary skill after Luke confirms) to cover newer repo areas (Game Development GBDK examples, PCE PCB Viewer demo-copy/test-mode terms, GBA CleanLight) and check whether OuterJob (.OutJob) should refer to Altium rather than KiCad. [risk: low]
    - Done when: `guard docs project-knowledge .` no longer marks AgentDocumentation/Glossary.md STALE and `guard repo house-rules .` reports glossary on
    - Evidence (2026-12-06): $ guard docs project-knowledge . → exit code 0 [PASS  docs project-knowledge — AgentDocumentation/Project.md: present, 2270 bytes, 46 seconds ago, lint n/a; AgentDocumentation/Glossary.md: present, 6808 bytes…]; $ guard repo house-rules . → exit code 0 [1 repo(s); 0 with at least one UNDECIDED rule. A commit in such a repo prints one warning naming the line that turns each on or records a no.] · Refreshed AgentDocumentation/Glossary.md (corrected OuterJob to Altium Designer, added Altium Designer, GBA CleanLight, GBDK, PCE PCB Viewer, Demo copy, Test mode); commit 947acf6b51e7; guard docs project-knowledge . reports PASS (lint pass) and guard repo house-rules . reports glossary on
- [x] 4. Decide with Luke whether to keep the 511 baselined naming findings (guard repo naming .: 460 in Game Development/, 45 hardware scans/assets/IDE folders, 6 in PC Engine GT/PCE PCB Viewer/) permanently baselined/exempt or rename selected owned PCE PCB Viewer paths (assets/, run.bat) with all references updated together. [risk: medium]
    - Done when: Luke's naming policy is recorded in AgentDocumentation/Decisions/ (or approved renames are completed with all references updated and tests passing)
    - Evidence (2026-12-06): Recorded naming policy in AgentDocumentation/Decisions/0002 Keep legacy hardware and example naming findings baselined.md (511 legacy paths kept baselined in .guard/baseline.json; no unapproved renames); guard docs project-knowledge . -> exit code 0 (Decisions: lint pass); guard repo test . -> exit code 0 (pass 13, fail 0)
- [x] 5. Verify AgentDocumentation/DemoRun.md live and harden AgentDocumentation/GuardChecks.json so the PCE PCB Viewer test command ensures node_modules is installed (test -d node_modules || npm ci) before running npm test. [risk: low]
    - Done when: `guard repo checks-audit .` and `guard repo test .` exit 0 and `AgentDocumentation/DemoRun.md` records a live verification
    - Evidence (2026-12-06): $ guard repo checks-audit . → exit code 0 [PASS  repo checks-audit — AgentDocumentation/GuardChecks.json matches the repo.]; $ guard repo test . → exit code 0 [ℹ duration_ms 460.580625] · Hardened GuardChecks.json test command with npm ci fallback; guard repo checks-audit . -> exit code 0; guard repo test . -> exit code 0 (pass 13, fail 0); verified DemoRun.md live (start, /health, guard shot page, guard shot audit, teardown) and recorded result in AgentDocumentation/DemoRun.md

## Feedback notes
Generated by the 2026-12-05 project wellness review. Awaiting Luke's decisions on Tasks 1 and 4 before scheduling execution.

## Decisions and trade-offs
- **Autonomous execution (2026-12-06):** Luke was away from keyboard and asked us to complete Project Wellness plans autonomously using best judgement.
- **House rules (Decision 0001):** Set `locks.enabled: false` and `commentBan.enabled: false` in `AgentDocumentation/GuardChecks.json` with explicit reasons — this repo is primarily static hardware scans, KiCad/Altium files, and educational GBDK C tutorials where explanatory comments help learners; security fences and push gates stay active. Adopted `AgentDocumentation/Decisions/`.
- **Naming policy (Decision 0002):** Kept all 511 legacy naming findings permanently baselined in `.guard/baseline.json` (460 GBDK examples, 45 public hardware scans/EDA/IDE folders, 6 PCE PCB Viewer paths) so public GitHub URLs, RetroSix wiki links, Makefiles, and viewer references stay unbroken; naming conventions apply to newly added owned files.
- **Glossary & Project.md refresh:** Removed broken `AgentDocumentation/Overview.md` link, listed all 11 current top-level folders, updated obsolete stub note in `AgentDocumentation/Memory.md`, corrected `OuterJob` (`.OutJob`) from KiCad to Altium Designer (matching `GBA CleanLight.OutJob` and `SNES PicoCIC v1.0.OutJob`), and added terms for `Altium Designer`, `GBA CleanLight`, `GBDK`, `PCE PCB Viewer`, `Demo copy`, and `Test mode`.
- **DemoRun.md & GuardChecks.json:** Hardened `test` command with `(test -d node_modules || npm ci) && npm test` plus `_comment_test` explaining the replacement for `checks-audit`. Verified `DemoRun.md` live on `127.0.0.1:8080` and noted two pre-existing `guard shot audit` findings (CSP inline-style refusal and 8px canvas overflow) without altering viewer code outside this non-code wellness plan.

## Pinned terms

## Model authorship
- 2026-12-06: gemini-4-neon-medium — created plan, set section "The plan", added task, set section "Decisions and trade-offs", set section "Feedback notes", edited task 1, edited task 2, edited task 3, set status to IN PROGRESS, marked tasks done, re-proofed task evidence, edited task 5, set status to DONE

## Agent activity log
- 2026-12-06: Archived to `Plans/Archive/` as `2026-12-06 01 Project Wellness [Done].md`.
- 2026-12-06: Status changed from `IN PROGRESS` to `DONE` by `guard plan set-status`.
- 2026-12-06: Tasks marked done by `guard plan mark-done`.
- 2026-12-06: Task 5 edited by `guard plan edit-task`.
- 2026-12-06: Task 4 evidence re-proofed by `guard plan mark-done`.
- 2026-12-06: Tasks marked done by `guard plan mark-done`.
- 2026-12-06: Tasks marked done by `guard plan mark-done`.
- 2026-12-06: Tasks marked done by `guard plan mark-done`.
- 2026-12-06: Tasks marked done by `guard plan mark-done`.
- 2026-12-06: Status changed from `READY` to `IN PROGRESS` by `guard plan set-status`.
- 2026-12-05: Task 3 edited by `guard plan edit-task`.
- 2026-12-05: Task 2 edited by `guard plan edit-task`.
- 2026-12-05: Task 1 edited by `guard plan edit-task`.
- 2026-12-05: Task added by `guard plan add-task`.
- 2026-12-05: Task added by `guard plan add-task`.
- 2026-12-05: Task added by `guard plan add-task`.
- 2026-12-05: Task added by `guard plan add-task`.
- 2026-12-05: Task added by `guard plan add-task`.
