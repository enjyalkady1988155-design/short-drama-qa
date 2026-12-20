![Short Drama QA](banner.svg)

# Short Drama — Episode QA (case study)

![Short Drama QA case study](docs/screenshot.svg)

Release-gate QA for AI short-drama episodes: automated audit workflows plus a human-review gate, documented across a 30-episode catalogue. **Case study only** — there is no code to run in this repository, and the media/source archive is not published.

## What it does

Documents the QA system that decided whether an AI-generated episode was allowed to ship: automated audits first, then a human gate, with a hold decision whenever any check failed. At the last recorded audit, **0 of 30 episodes passed the gate** — recorded honestly, because catching that before release is exactly what the gate is for.

## The problem

AI-generated short-drama episodes fail silently: continuity breaks between shots, audio problems, format issues. Without a release gate, every episode looks "done" until a viewer finds the defect.

## How it works

1. **Episode enters the pipeline** — each generated episode is registered in the catalogue with its status, instead of living as a loose media file.
2. **Automated audit** — Python audit workflows (run in CI on the original repository) check the episode for the mechanical failure classes: continuity, audio and format.
3. **Human-review gate** — automated checks cannot judge story coherence, so a human review step sits between audit and release. No silent auto-release.
4. **Decision: release or hold** — an episode ships only if every check passes; failures are held with their reasons, and status is reported across the whole 30-episode catalogue so progress (or the lack of it) is visible at a glance.

## Quick start — case study: how the system worked

There is nothing to install here. To apply the same pattern to a generated-media catalogue:

1. Register every episode/asset in one catalogue with an explicit status field.
2. Automate the mechanical checks (format, audio, continuity signals) and run them in CI on every change.
3. Put a human gate after the automation; define "pass" as *all* checks green, not most of them.
4. Report the pass rate honestly (here: 0/30 at last audit) and treat holds as the system working, not failing.

## Example output

Illustrative verdict shape (not a real episode record):

```text
Episode: <id>            Catalogue: 30 episodes
Automated audit:         FAIL — audio / continuity findings listed
Human review:            not reached (audit must pass first)
Decision:                HOLD — not released
Catalogue pass rate:     0/30 at last audit
```

## Features (of the documented system)

- Release gate with two layers: automated audit + human review
- Catalogue-level status reporting, not per-file guesswork
- Hold-by-default: failure reasons recorded, nothing ships silently
- Honest metrics — a 0/30 pass rate published as-is

## Tech stack

Python audit workflows, GitHub Actions CI, QA process design. (Original code/media archive not republished — see Status.)

## Tests

No tests run from this repository; it contains no code. Verification in the original system was the audit workflows running in CI plus the human gate, and the recorded outcome was 0/30 episodes passing at last audit.

## Original vs ready-made

Ready-made media-QC tools check files (codecs, loudness, silence, format compliance) and do that part well. They do not decide whether a generated episode is *releasable* — story continuity and overall coherence still need a human judgment, and someone has to own the release/hold decision and the catalogue-level picture. The original work here was that decision layer and process design around automated audits, not a new media checker.

## Status

Case study. The original repository was on a previous account that is no longer accessible, and the code archive is large and media-heavy, so this repository documents the system instead of republishing it. Pre-revenue; no episodes were released through the gate at last audit.

## Privacy

This repository contains no client data, no media, no credentials and no personal contact details. Figures are catalogue aggregates only.

---
Part of the portfolio of **Enjy Alkady** — AI operations & automation for small businesses (Egypt / GCC). More projects: https://github.com/enjyalkady1988155-design
