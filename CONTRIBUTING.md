# Contributing to AURUM Framework

First off, thank you for considering contributing to AURUM! This cognitive extraction system is built on the principle that **connection is value** (Law L03), and your contributions help strengthen those connections.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Project Structure](#project-structure)
- [Submission Guidelines](#submission-guidelines)
- [Style Guide](#style-guide)

---

## Code of Conduct

This project follows a simple principle: **be excellent to each other**. We're all here to build something valuable. Treat others with respect, assume good intent, and focus on the work.

---

## How Can I Contribute?

### Reporting Bugs

Before creating a bug report, please check existing issues. When creating a report, include:

- **Clear title** describing the issue
- **Steps to reproduce** the behavior
- **Expected behavior** vs actual behavior
- **Environment details** (OS, Claude Code version)
- **Relevant logs** from `40-meta/` if applicable

### Suggesting Enhancements

AURUM has a built-in evolution system. For major changes:

1. Check `70-evolution/prds/` for similar proposals
2. Open an issue with the `enhancement` label
3. Describe the problem and proposed solution
4. Reference any relevant Laws (L01-L10) affected

### Contributing Code

1. **Small fixes**: Direct PRs welcome
2. **New features**: Open an issue first to discuss
3. **New agents**: Follow the 7-layer architecture specification

---

## Development Setup

### Prerequisites

- [Claude Code CLI](https://claude.ai/claude-code)
- [Obsidian](https://obsidian.md/) (optional, for viewing)
- Git

### Setup Steps

```bash
# 1. Fork the repository on GitHub

# 2. Clone your fork
git clone https://github.com/YOUR_USERNAME/aurum-framework.git
cd aurum-framework

# 3. Add upstream remote
git remote add upstream https://github.com/joaolozano-lendario/aurum-framework.git

# 4. Copy configuration
cp config.example.yaml config.yaml

# 5. Open in Claude Code
claude

# 6. Verify setup
/AURUM:tasks:check-status
```

---

## Project Structure

```
aurum-framework/
├── 00-system/           # Core system files
│   ├── agents/          # Agent definitions (40 agents)
│   ├── contracts/       # Inter-agent contracts
│   ├── knowledge/       # System knowledge bases
│   ├── schemas/         # YAML schemas for validation
│   └── workflows/       # Pipeline definitions
├── 70-templates/        # Artifact templates
├── 90-docs/             # Documentation
└── .claude/commands/    # Slash commands
```

### Key Files

| File | Purpose |
|------|---------|
| `CLAUDE.md` | System identity and behavior |
| `STATE.yaml` | System consciousness (do not commit personal state) |
| `config.yaml` | User configuration (do not commit) |
| `config.example.yaml` | Configuration template |

---

## Submission Guidelines

### Commit Messages

Follow conventional commits:

```
type(scope): description

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation only
- `refactor`: Code change that neither fixes nor adds
- `test`: Adding tests
- `chore`: Maintenance

**Examples:**
```
feat(agents): add meta-cognitive layer to insight-miner
fix(normalizer): handle edge case in link validation
docs(readme): update quick start section
```

### Pull Request Process

1. **Update documentation** if behavior changes
2. **Test your changes** with `/AURUM:tasks:check-status`
3. **Follow the style guide** below
4. **Request review** from maintainers

### PR Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Refactoring

## Testing
How did you test this?

## Laws Affected
Which of the 10 Laws does this change relate to?

## Checklist
- [ ] I've read CONTRIBUTING.md
- [ ] My code follows the style guide
- [ ] I've updated relevant documentation
- [ ] I've tested with check-status
```

---

## Style Guide

### Agent Definitions

Agents follow the 7-layer architecture:

```yaml
---
id: agent-name
type: agent
role: thinker|executor|hybrid
squad: alpha|omega|sigma|phoenix|delta|gamma|zeta
version: "1.0.0"
---

# Layer 1: Knowledge Substrate
## Domain Expertise
...

# Layer 2: Cognitive Processing
## Mental Models
...

# Layer 3: Execution Capabilities
## Core Functions
...

# Layer 4: Personality Calibration
## Voice
...

# Layer 5: Context Adaptation
## Mode Switching
...

# Layer 6: Meta-Cognitive Awareness
## Self-Observation
...

# Layer 7: Knowledge Base Integration
## Handoff Protocols
...
```

### Slash Commands

Commands must be LIVE (executable):

```markdown
# Command Name - Description

> **THIS COMMAND EXECUTES. USES TOOLS. CREATES FILES.**

## STEP 1: [Action]
EXECUTE: Tool call

## STEP N: PRESENT RESULT
+==================================================================+
|                     RESULTADO                                    |
+==================================================================+
```

### YAML Frontmatter

All artifacts require valid frontmatter:

```yaml
---
id: TYPE-YYYYMMDD-SEQ
type: methodology|framework|insight|content-idea
created: YYYY-MM-DDTHH:MM:SSZ
source: "source reference"
confidence: 0.0-1.0
connections:
  - "[[Related-1]]"
  - "[[Related-2]]"
  - "[[Related-3]]"   # Minimum 3 (Law L03)
tags:
  - tag1
  - tag2
---
```

### Naming Conventions

| Entity | Pattern | Example |
|--------|---------|---------|
| Methodology | MTH-YYYYMMDD-SEQ | MTH-20260204-001 |
| Framework | FWK-YYYYMMDD-SEQ | FWK-20260204-001 |
| Insight | INS-YYYYMMDD-SEQ | INS-20260204-001 |
| Content Idea | CTI-YYYYMMDD-SEQ | CTI-20260204-001 |
| Pattern | PAT-YYYYMMDD-SEQ | PAT-20260204-001 |
| PRD | PRD-SEQ | PRD-007 |

---

## Questions?

- Open an issue with the `question` label
- Check existing [Discussions](https://github.com/joaolozano-lendario/aurum-framework/discussions)

---

*Thank you for helping make AURUM better!*
