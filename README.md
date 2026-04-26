# Better-Call-Claude Code Guidelines

Workspace CLAUDE.md template for legal professionals using the
[BetterCallClaude](https://github.com/fedec65/bettercallclaude) plugin
with Claude Cowork or Claude Code CLI.

---

## What this is

`CLAUDE.md` is a behavioral instruction file that Claude reads before executing tasks
in your workspace. This template configures Claude to operate correctly inside a
Swiss legal environment with BetterCallClaude installed.

It encodes:
- Jurisdiction-first thinking before every response
- Mandatory privacy gate via the local Ollama classifier (Anwaltsgeheimnis, Art. 321 StGB)
- MCP server selection by task pattern (statute / case law / commentary / citation)
- Hard citation rules — no BGE/ATF/DTF assertions without verification
- Agent routing by task type
- Legal output structure (IRAC, strategy memo, opinion)
- Multilingual standards (DE/FR/IT/EN)
- Mandatory disclaimer on every output
- Failure mode table

---

## Installation

Copy `CLAUDE.md` into the root of your legal workspace:

```bash
curl -fsSL https://raw.githubusercontent.com/fedec65/Better-Call-Claude-Code-Guidelines/main/CLAUDE.md \
  -o CLAUDE.md
```

Or clone and copy manually:

```bash
git clone https://github.com/fedec65/Better-Call-Claude-Code-Guidelines.git
cp Better-Call-Claude-Code-Guidelines/CLAUDE.md /path/to/your/workspace/
```

Claude Cowork reads `CLAUDE.md` automatically from the workspace root.
No further configuration required.

---

## Merging with firm-specific rules

If you already have a `CLAUDE.md`, append your firm rules after the last section.
The BetterCallClaude sections must come first — firm overrides go at the bottom:

```markdown
# ... (BetterCallClaude sections 1–12 unchanged) ...

---

## Firm Overrides — [Your Firm Name]

- Always use [house citation style]
- Default canton: [ZH / GE / BE / …]
- Preferred drafting language: [DE / FR / IT]
- [Add firm-specific rules here]
```

Do not modify sections 2 (Privacy Gate) or 4 (Citation Rules) — these are safety rules.

---

## Requirements

- [BetterCallClaude plugin](https://github.com/fedec65/bettercallclaude) installed
- Ollama running locally (required for the privacy gate in section 2)
- Claude Cowork or Claude Code CLI

---

## Files

| File | Description |
|---|---|
| `CLAUDE.md` | Workspace template — copy this into your legal workspace |
| `example.md` | Design rationale and annotated comparison with a generic CLAUDE.md |

---

## Plugin

BetterCallClaude: [bettercallclaude.ch](https://bettercallclaude.ch) · [GitHub](https://github.com/fedec65/bettercallclaude)
