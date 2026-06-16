# se-current-state-generator

Transform customer discovery transcripts into evidence-based current-state architecture diagrams, flow explanations, pain points, and a FoDE-grounded senior analysis.

**Triggers:** "current state", "architecture diagram", "discovery transcript", "as-is architecture", "create as-is diagram", "analyze this transcript".

## Prerequisites

- Python 3 (for the bundled `style-guard` hook).
- A PDF reader capable of parsing `fundamentals-of-data-engineering.pdf` (bundled reference).

## Setup

1. Edit `config.json` with your identity and paths (name, signature, customer-folder root).
2. Install:
   ```
   https://github.com/sfc-gh-ldeleyritz/commercial-plugin-library/tree/main/plugins/se-current-state-generator
   ```
3. Restart Cortex Code; `/plugin list` to confirm.

## Layout

```
se-current-state-generator/
  .cortex-plugin/plugin.json
  config.json   .gitignore
  hooks/  hooks.json  style-guard.py
  skills/current-state-generator/
    SKILL.md
    fundamentals-of-data-engineering.pdf
```
