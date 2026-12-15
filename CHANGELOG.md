# Changelog

All notable changes to this repo are documented here. Format loosely follows
[Keep a Changelog](https://keepachangelog.com/); skills are independent, so entries name
the skill they touch.

## [Unreleased]

### Changed
- Generalized repo docs, plugin metadata, and machine-health worktree discovery wording.
- Added public-repo guardrails: CI hygiene checks, CODEOWNERS, contribution guidance,
  security policy, PR template, and Dependabot configuration for GitHub Actions.

### Added
- Added `knowledge-base-starter`, a prompt-first, OS-agnostic skill that scaffolds a personal
  planning knowledge base (read-first, append-last) from bundled templates.
- Added `pr-review-draft`, a prompt-first, OS-agnostic skill for producing PR review drafts.
- Repo skeleton: `install.sh` (per-skill symlink installer), `skills/`, `harness/`,
  `templates/skill-template/`, Claude + Codex install adapters.

## [0.1.0] — 2026-06-30
- Initial repo.
