# 0002 Keep legacy hardware and example naming findings baselined

Status: Accepted
Date: 2026-12-06

## Context

guard repo naming . reports 511 baselined findings: 460 in Game Development/ (GBDK examples and tutorials), 45 in public hardware board scans and EDA/IDE folders, and 6 in PC Engine GT/PCE PCB Viewer/ (assets/ images and run.bat).

## Decision

Keep all 511 legacy paths permanently baselined in .guard/baseline.json rather than renaming them; apply naming conventions only to newly added owned files.

## Alternatives considered

Rename owned PC Engine GT/PCE PCB Viewer/ paths (assets/, run.bat) and update references, or rename hardware scan files.

## Consequences

Public GitHub URLs, RetroSix wiki links, GBDK tutorial Makefiles, and existing viewer asset references remain unbroken; no unapproved renames are performed.
