# Daily Growth Review V3.1

[English](README.md) | [简体中文](README.zh-CN.md) | [Version history](docs/version-history.md)

> Turn reflection into verified behavior change and retrievable long-term knowledge.

![Daily Growth Review V3.1 overview](assets/v3.1/en/01-overview.svg)

`daily-growth-review` is a V3.1 Skill for Codex, Claude Code, and DeepSeek. It preserves the V2 evidence-based review system and adds interactive coaching, correction tracking, optional mentor council, health context, photo review, and second-brain synchronization.

## What V3.1 adds

- **Interactive coaching** asks one high-value question at a time and adapts after real answers.
- **Correction registry** keeps a stable `issue_id`, separates action evidence from outcome evidence, and reopens recurring issues.
- **Mentor council** selects 2–3 complementary lenses only with user authorization.
- **Health context** uses authorized Apple Health or wearable records as contextual evidence, never as diagnosis.
- **Photo review** preserves every original and treats generated covers as derivative visual material.
- **Second-brain sync** uses stable IDs, upsert semantics, read-back verification, and visible conflicts.
- **V2 continuity** retains fair comparison, 0–4 evidence scoring, weighted outcomes, delayed recall, Capture Inbox, and privacy boundaries.

## Core workflow

1. Establish date range, timezone, review mode, profile context, and data coverage.
2. Load relevant private records and audit prior action and outcome evidence.
3. Treat the user's account as the mainline and external records as confidence-ranked patches.
4. Select one or two supported issues and ask the next question that can change the decision.
5. Confirm the correction, acceptance evidence, deadline, and review trigger.
6. Build one primary outcome with 3–5 weighted subtasks totaling 100 and at most two support tasks.
7. Test delayed recall before showing previous explanations.
8. Emit a stable Markdown/YAML record and report every connector action as attempted, verified, failed, or unavailable.

## Privacy and connector boundary

Real profiles, health records, photos, transcripts, database IDs, Vault paths, and credentials remain outside the public repository. No write, reminder, upload, health read, or media sync is reported as complete without successful tool output and verification.

## Package structure

```text
assets/v3.1/                  V3.1 overview graphics
daily-growth-review/          Codex Skill and V2-compatible references
claude/daily-growth-review/   Claude mirror
deepseek/                     Prompt pack and API example
shared/core-method.md         Platform-neutral contract
tests/                        Release and behavior validation
```

## Releases

V1 and V2 remain available through their historical tags. `main` contains the latest V3.1 upgrade while preserving the V2 contracts.

## License

MIT
