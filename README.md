# Claude Configuration & Skills

This repository contains my personal Claude configuration, custom skills, and workflow instructions.

## What is this?

This is the `~/.claude` directory where Claude stores configuration, custom skills, and session data. By keeping it in version control, I can:

- Track changes to custom skills and workflows
- Share skills with others
- Sync configuration across machines
- Collaborate on skill development

## Repository Structure

```
.claude/
├── CLAUDE.md                    # Workflow orchestration rules and task management guidelines
├── skills/                      # Custom Claude skills
│   ├── notebook-cleanup/        # Jupyter notebook refactoring and cleanup
│   └── skill-creator/           # Guide for creating new skills
├── cache/                       # Runtime cache (not tracked)
├── debug/                       # Debug logs (not tracked)
├── statsig/                     # Analytics data (not tracked)
└── todos/                       # Session task tracking (not tracked)
```

## Skills

Skills are modular packages that extend Claude's capabilities with specialized knowledge and workflows.

### Available Skills

#### [notebook-cleanup](skills/notebook-cleanup/)
Comprehensive Jupyter notebook cleanup and refactoring. Converts messy notebooks into well-structured, reproducible code following Python best practices while preserving behavior.

**Use for:**
- Cleaning up Jupyter notebooks
- Standardizing notebook structure
- Converting to Jupytext percent format
- Improving reproducibility

#### [skill-creator](skills/skill-creator/)
Complete guide for creating effective Claude skills. Includes templates, validation scripts, and best practices.

**Use for:**
- Creating new skills
- Understanding skill architecture
- Learning skill design patterns

## Using These Skills

### Option 1: Clone to ~/.claude

```bash
# Backup existing .claude directory if it exists
mv ~/.claude ~/.claude.backup

# Clone this repository
git clone https://github.com/yourusername/claude-config.git ~/.claude
```

### Option 2: Use in a Workspace

Clone this repository into any workspace and Claude will be able to use the skills:

```bash
git clone https://github.com/yourusername/claude-config.git
cd claude-config
```

Skills in the workspace's `.claude/skills/` directory are automatically available.

## Creating New Skills

See [skills/skill-creator/](skills/skill-creator/) for comprehensive guidance on creating your own skills.

Quick start:

```bash
cd ~/.claude/skills/skill-creator
python scripts/init_skill.py my-new-skill --path ../my-new-skill
```

## Contributing

This is a personal configuration repository, but you're welcome to:

- Fork and adapt for your own use
- Suggest improvements to skills via issues
- Share your own skills for inspiration

## License

Skills may have individual licenses (see skill directories). Configuration files are provided as-is for reference.
