# Changelog

All notable changes to this project are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added
- `scripts/pack-chat.ps1`, which builds a Claude chat (claude.ai) edition zip from the same skill source.
- Dated notes for Claude Opus 5.6, Sonnet 5.6 and Haiku 5.5.

## [0.1.0] - 2026-11-22

First public release.

### Added
- The `cold-start-brief` skill with five variants: new kickoff, optimize an existing prompt, repair or refresh, facts-only second opinion, and research.
- A fetch of the target model's current official prompting guide on every run, with short dated notes on what to look for.
- An optional private profile at `~/.claude/cold-start-brief-profile.md`, and an invented example of one.
- A plugin manifest and a marketplace manifest, so the repo installs as its own marketplace.
- An invented sample project and a sample handoff written for it.
