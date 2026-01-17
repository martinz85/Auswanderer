# BMad Method Installation

**Version:** 6.0.0-alpha.23  
**Installed for:** Cursor IDE

## Quick Start

Use Cursor's slash commands to access agents:

| Command | Agent | Description |
|---------|-------|-------------|
| `/bmad/bmm/agents/pm` | John (PM) | Product requirements, PRD creation |
| `/bmad/bmm/agents/analyst` | Mary (Analyst) | Research, brainstorming, analysis |
| `/bmad/bmm/agents/architect` | Winston (Architect) | System architecture, ADRs |
| `/bmad/bmm/agents/dev` | Amelia (DEV) | Story implementation, coding |
| `/bmad/bmm/agents/sm` | Bob (SM) | Sprint planning, story preparation |
| `/bmad/bmm/agents/quick-flow-solo-dev` | Barry | Quick Flow development |
| `/bmad/bmm/agents/tea` | Murat (TEA) | Test architecture |
| `/bmad/bmm/agents/ux-designer` | Sally (UX) | UX design |
| `/bmad/core/agents/bmad-master` | BMad Master | Orchestration |

## Key Workflows

| Command | Description |
|---------|-------------|
| `/bmad/bmm/workflows/workflow-init` | Initialize a new project |
| `/bmad/bmm/workflows/create-prd` | Create Product Requirements Document |
| `/bmad/bmm/workflows/create-architecture` | Create system architecture |
| `/bmad/core/workflows/party-mode` | Multi-agent collaboration |
| `/bmad/core/workflows/brainstorming` | Facilitated brainstorming |

## Folder Structure

```
_bmad/
├── core/           # Core module (always installed)
│   ├── agents/     # Core agents
│   ├── workflows/  # Core workflows (party-mode, brainstorming)
│   └── config.yaml
├── bmm/            # BMad Method module
│   ├── agents/     # BMM agents (PM, Architect, DEV, etc.)
│   ├── workflows/  # BMM workflows (PRD, architecture, etc.)
│   └── config.yaml
├── _config/        # User customizations
└── README.md       # This file

_bmad-output/       # Generated documents (PRD, architecture, etc.)

.cursor/
└── commands/
    └── bmad/       # Cursor slash commands
```

## Getting Started

1. Run `/bmad/bmm/agents/analyst` to load the Analyst agent
2. Ask it to run `workflow-init` to initialize your project
3. Follow the guided workflow to plan and build your project

## Documentation

- [BMad Method Docs](https://docs.bmad-method.org)
- [GitHub Repository](https://github.com/bmad-code-org/BMAD-METHOD)
- [Discord Community](https://discord.gg/gk8jAdXWmj)

