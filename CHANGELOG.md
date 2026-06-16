# Changelog

Format follows [Keep a Changelog](https://keepachangelog.com/); versioning is [SemVer](https://semver.org/).

---

## [1.0.0] - 2026-06-10

First release. Standalone plugin migrated from the legacy skill.

### Added
- **`current-state-generator`** skill (v1.0) - Evidence-based current-state architecture diagrams from discovery transcripts, with Mermaid output, pain points, FoDE-grounded senior POV, and a Snowflake-branded 1920x1080 SVG diagram.
- **`hooks/style-guard.py`** - PostToolUse hook blocking em-dash/en-dash, emojis, and banned AI-telltale words in generated artefacts. Fails open.
- **`config.json`** - Per-user identity, voice profile, and paths (single override point for team reuse).
- `.cortex-plugin/plugin.json` manifest (Cortex-only), README, `.gitignore`.
- Bundled reference: `fundamentals-of-data-engineering.pdf`.
