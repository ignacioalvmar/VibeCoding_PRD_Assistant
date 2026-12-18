# Vibecoding PRD Assisstant

Tool-neutral version of the Product Requirement Document (PRD) Co-Pilot. It follows the open Agent Skills format (a folder with a `SKILL.md`), so the same folder works in Claude, Cursor, Antigravity, Codex, Gemini CLI, GitHub Copilot and other compatible agents.

```
prd-copilot/
├── SKILL.md                    # instructions + name/description frontmatter
└── references/
    └── prd-template.md         # the 11-section PRD structure
```

## Install

Copy the whole `prd-copilot` folder (not just SKILL.md) into one of these locations.

| Tool                       | Project (shared via git)                                        | Personal (all projects)                                          |
| -------------------------- | --------------------------------------------------------------- | ---------------------------------------------------------------- |
| Claude.ai / Claude Desktop | Upload `prd-copilot.zip` under Settings > Capabilities > Skills |                                                                  |
| Claude Code                | `.claude/skills/prd-copilot/`                                   | `~/.claude/skills/prd-copilot/`                                  |
| Cursor                     | `.cursor/skills/prd-copilot/` or `.agents/skills/prd-copilot/`  | `~/.cursor/skills/prd-copilot/` (also reads `~/.claude/skills/`) |
| Antigravity                | `.agents/skills/prd-copilot/`                                   | `~/.gemini/config/skills/prd-copilot/`                           |
| Codex                      | `.agents/skills/prd-copilot/`                                   | `~/.codex/skills/prd-copilot/`                                   |

Tip: `.agents/skills/` in the project root is picked up by Cursor, Antigravity and Codex at once.

## Use

The agent loads the skill automatically when you ask for a PRD ("Here's my project pitch, help me turn it into a full PRD"). You can also call it directly with `/prd-copilot` in tools that support slash invocation.

In IDE agents the final PRD is saved as `PRD.md` in the project root, ready to hand to the coding agent as context.
