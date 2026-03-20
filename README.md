# persuasion-audit-engine

A modular AI-ready persuasion review skill designed to assess, diagnose, and improve persuasive writing before rewriting.

## What it does

Persuasion Audit Engine analyzes writing for persuasive strength across:
- emails
- DMs
- LinkedIn posts and articles
- landing pages
- website copy
- founder and outreach messaging
- high-stakes personal messages

It is designed to:
- identify explicit and implied goals
- diagnose what is helping or hurting those goals
- return annotated suggestions
- prioritize the highest-leverage fixes
- preserve voice unless told otherwise

## Default behavior

- fast pass by default
- deep dive for higher-stakes or longer writing
- no full hypnotic-writing pass unless requested or clearly relevant
- rewrite only if asked

## Architecture

Primary skill entrypoint for registries and runners:
- `SKILL.md`

The root `SKILL.md` acts as the orchestration layer.
It stays concise and points to modular reference files only when they are needed.

## File map

- `SKILL.md` - overview and operating rules
- `reference/channels.md` - channel-specific review priorities
- `reference/scoring.md` - scorecard guidance
- `reference/hypnotic-pull.md` - optional stronger hook and momentum pass
- `reference/workflows.md` - fast pass and deep dive usage patterns
- `reference/guardrails.md` - ethics and calibration rules
- `reference/prompt-templates.md` - reusable invocation templates
- `examples/` - sample review formats
- `TEST-PROMPTS.md` - test inputs for evaluation
- `SOURCES.md` - framework influences and synthesis notes
- `CREATOR.md` - creator attribution and package context
- `CHANGELOG.md` - version history
- `PACKAGE-DESCRIPTION.md` - package framing for sharing and registries

## Notes

This skill keeps goal-awareness central without flattening the deeper persuasion read. It is built to preserve subtext, implied motives, tone leaks, trust signals, friction, and emotional dynamics.

## Packaging

For clean registry uploads, create a separate export folder and copy only the real package files into it.
Exclude:
- `.git`
- `.DS_Store`
- `.gitignore`
- editor metadata such as `.idea` or `.vscode`
