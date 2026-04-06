# VibeCoding Workflow Templates

> **Template by sunny | 桑尼資料科學 channel | v2.0.0**

---

## This Repo Contains

**1. Claude Code Starter Template** -- Clone-and-go project initialization
**2. Software Development Workflow Templates** -- 17 templates covering the full product development lifecycle

---

## Part 1: Claude Code Starter Template

### Quick Start (3 Steps)

**Step 1: Clone and rename**

Windows (PowerShell):
```powershell
git clone https://github.com/Zenobia000/VibeCoding_Workflow_Templates.git my-project
cd my-project
Remove-Item -Recurse -Force .git
```

Mac / Linux:
```bash
git clone https://github.com/Zenobia000/VibeCoding_Workflow_Templates.git my-project
cd my-project
rm -rf .git
```

**Step 2: Start Claude Code**
```bash
claude
```

**Step 3: Type `/init-project`**

The wizard walks you through:

| Question | Example |
|:---|:---|
| Project name? | `my-awesome-app` |
| Description? | `A task management API` |
| Project type? | Simple / Standard / AI-ML |
| Language? | Python / JavaScript / TypeScript / ... |
| GitHub? | Create new / Connect existing / Skip |

Done. Claude Code creates your project structure, `.gitignore`, `README.md`, and project-specific `CLAUDE.md`.

### How It Works

| Mechanism | File | Purpose |
|:---|:---|:---|
| Auto-load on startup | `CLAUDE.md` | Claude Code reads this automatically |
| `/init-project` command | `.claude/skills/init-project/SKILL.md` | Registered as a custom slash command |

No magic markers, no hacks. Just Claude Code's built-in features.

### Troubleshooting

- **`/init-project` not found?** -- Make sure `.claude/skills/init-project/SKILL.md` exists. The `.claude` folder is hidden by default.
- **Claude doesn't mention initialization?** -- Check that `CLAUDE.md` is in the project root.
- **Don't have Claude Code?** -- `npm install -g @anthropic-ai/claude-code`
- **Don't have GitHub CLI?** -- Windows: `winget install GitHub.cli` / Mac: `brew install gh` / Linux: `sudo apt install gh`

---

## Part 2: Software Development Workflow Templates

17 templates covering planning through maintenance. See [software/INDEX.md](./software/INDEX.md) for the full index.

### Template Overview

| Phase | Templates | Purpose |
|:---|:---|:---|
| Overview | 01 | Workflow manual, mode selection (Full / MVP) |
| Planning | 02-03 | PRD, BDD scenarios |
| Architecture | 04-06 | ADR, system design, API spec |
| Detailed Design | 07-10 | Module spec, project structure, dependencies, class diagrams |
| Development | 11-12, 17 | Code review, frontend architecture, information architecture |
| Security & Deploy | 13-14 | Security checklist, deployment & operations |
| Maintenance | 15-16 | Documentation guide, WBS development plan |

### Using Templates in Your Project

After `/init-project`, the `software/` directory contains all 17 templates. You can:
- Reference them as development guides
- Copy specific templates into your project docs
- Remove them if not needed

---

## Directory Structure

```
VibeCoding_Workflow_Templates/
├── CLAUDE.md                              # Claude Code auto-loaded init trigger
├── .claude/skills/init-project/SKILL.md   # /init-project command
├── README.md                              # This file
├── software/                              # 17 workflow templates
│   ├── INDEX.md                           # Template index & navigation
│   ├── 01_workflow_manual.md
│   ├── 02_project_brief_and_prd.md
│   └── ... (03-17)
└── archive/                               # Original CLAUDE_TEMPLATE files
    ├── CLAUDE_TEMPLATE.md
    ├── CLAUDE_TEMPLATE_en.md
    ├── CLAUDE_TEMPLATE_zh-TW.md
    └── Claude Code install scripts.rtf
```

---

**Template by sunny | 桑尼資料科學 channel | v2.0.0**
