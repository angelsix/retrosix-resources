# 0001 House rules for hardware resources repository

Status: Accepted
Date: 2026-12-06

## Context

Project wellness review flagged locks and commentBan as UNDECIDED in AgentDocumentation/GuardChecks.json, and AgentDocumentation/Decisions/ as missing.

## Decision

Set locks.enabled and commentBan.enabled to false in AgentDocumentation/GuardChecks.json with explicit reasons, and adopt AgentDocumentation/Decisions/ for repository decisions.

## Alternatives considered

Enable locks and commentBan globally or scoped to PC Engine GT/PCE PCB Viewer only.

## Consequences

Security fences and push gates remain active; educational GBDK C examples and hardware assets are not disrupted by code-repo locks; house-rules reports zero UNDECIDED columns.
