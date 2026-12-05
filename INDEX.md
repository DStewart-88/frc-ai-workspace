# Index

One line per doc. Update in the same commit as any doc that's added or changes status.

## Repo

| Doc | Status | What it is |
|---|---|---|
| `CLAUDE.md` | current | Rules every AI session follows |
| `README.md` | current | What this repo is, for people |
| `setup/2027-project.md` | current | Checklist for creating the 2027 claude.ai Project: instructions text, sync settings, memory setting |

## Knowledge

| Doc | Status | What it is |
|---|---|---|
| `knowledge/team.md` | current | Team rules, robot-code norms, practice habits that skew data, how results are framed for the team |
| `knowledge/decisions.md` | current | Dated decision log, with the 2026 decisions that carry over and whether each one shipped |
| `knowledge/control-system.md` | stub | Systemcore / WPILib 2027 changes as of Alpha 8, log locations and fetching, impact on our tools, what to check at kickoff |
| `knowledge/logging.md` | proposed | Robot-agnostic logging contract: identity (gains, battery ID, run label), power, commanded vs measured, gates, loop timing, per-bus CAN |
| `knowledge/robot-2027.md` | stub | Motors by subsystem, CAN map, power distribution |
| `knowledge/game-2027.md` | stub | Added at kickoff: match periods, scoring, electrical rules |

## Lessons

| Doc | Status | What it is |
|---|---|---|
| `lessons/lessons-2026.md` | current | 66 season-agnostic lessons from 2026, each with its source doc |
| `lessons/2026-baselines.md` | current | 2026 measured numbers to compare the 2027 robot against |

## Scripts

| Doc | Status | What it is |
|---|---|---|
| `scripts/wpilog_reader.py` | reference | Dependency-free WPILOG / AdvantageKit reader (one of three copies; see `scripts/README.md`) |

## Analyses

| Doc | Status | What it is |
|---|---|---|
| `analyses/2026-12-05-3476-systemcore-port.md` | reference | What porting a 2026 robot to Systemcore took, from 3476's roboRIO vs Systemcore code: renames, DS/controller layouts, dashboards, CAN layout, logging, brownout, and a port checklist with failure symptoms |
| `analyses/cd-digest/` | reference | One name-free summary per Chief Delphi digest run (topics, checked findings, Team 88 items). Not listed one by one. |

## Skills

| Doc | Status | What it is |
|---|---|---|
| `.claude/skills/subsystem-power-review/SKILL.md` | current | The 2026 log-based power review method, from scoping to a team-facing summary in amps |
| `.claude/skills/what-could-go-wrong/SKILL.md` | current | Pre-ship check of a change for bugs and side effects: verdict, risks, test plan |
| `.claude/skills/post-event-log-review/SKILL.md` | current | Log review after an event or event day: Pitwall, standard sweep, anomalies, write-up in `analyses/` |
| `.claude/skills/cd-digest/SKILL.md` | current | Chief Delphi digest: collect, choose, check claims, write a commentable Doc, tuned by Doug's comments (follow list and digests live in private Docs) |

## Archive

| Doc | Status | What it is |
|---|---|---|
| `archive/2026/INDEX.md` | current | All 56 docs from the 2026 Project, with a finding and status for each |
