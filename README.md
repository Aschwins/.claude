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

#### Core Utilities

- **[notebook-cleanup](skills/notebook-cleanup/)**: Comprehensive Jupyter notebook cleanup and refactoring.
- **[skill-creator](skills/skill-creator/)**: Complete guide for creating effective Claude skills.

#### Agent Workflow (AIHero)

- **[grill-me](skills/grill-me/)**: Interview the user relentlessly about a plan or design to reach shared understanding.
- **[write-a-prd](skills/write-a-prd/)**: Create a PRD through user interview, codebase exploration, and module design.
- **[prd-to-issues](skills/prd-to-issues/)**: Break a PRD into independently-grabbable GitHub issues.
- **[tdd](skills/tdd/)**: Practice test-driven development with a red-green-refactor loop.
- **[improve-codebase-architecture](skills/improve-codebase-architecture/)**: Explore your codebase to find opportunities for architectural improvement.

#### UI/UX Design & Frontend (Impeccable)

- **[adapt](skills/adapt/)**: Adapt designs for different screen sizes, devices, and platforms.
- **[animate](skills/animate/)**: Enhance features with purposeful animations and micro-interactions.
- **[arrange](skills/arrange/)**: Improve layout, spacing, and visual rhythm.
- **[audit](skills/audit/)**: Perform a comprehensive audit of interface quality.
- **[bolder](skills/bolder/)**: Amplify safe designs to make them more visually interesting.
- **[clarify](skills/clarify/)**: Improve unclear UX copy, error messages, and labels.
- **[colorize](skills/colorize/)**: Add strategic color to features that lack visual interest.
- **[critique](skills/critique/)**: Evaluate design effectiveness from a UX perspective.
- **[delight](skills/delight/)**: Add moments of joy, personality, and unexpected touches.
- **[distill](skills/distill/)**: Strip designs to their essence by removing unnecessary complexity.
- **[extract](skills/extract/)**: Extract and consolidate reusable components and design tokens.
- **[frontend-design](skills/frontend-design/)**: Create distinctive, production-grade frontend interfaces.
- **[harden](skills/harden/)**: Improve interface resilience and error handling.
- **[normalize](skills/normalize/)**: Normalize design to match your design system.
- **[onboard](skills/onboard/)**: Design or improve onboarding flows and first-time user experiences.
- **[optimize](skills/optimize/)**: Improve interface performance (speed, rendering, bundle size).
- **[overdrive](skills/overdrive/)**: Push interfaces past conventional limits with ambitious features.
- **[polish](skills/polish/)**: Do a final quality pass before shipping to fix alignment and spacing.
- **[quieter](skills/quieter/)**: Tone down overly bold or visually aggressive designs.
- **[teach-impeccable](skills/teach-impeccable/)**: A one-time setup to gather design context for your project.
- **[typeset](skills/typeset/)**: Improve typography by fixing font choices, hierarchy, and sizing.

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

### Option 3: Clone to ~/.agents for Codex

If you are using Codex, you can clone this repository directly to your `.agents` directory:

```bash
# Backup existing .agents directory if it exists
mv ~/.agents ~/.agents.backup

# Clone this repository
git clone https://github.com/yourusername/claude-config.git ~/.agents
```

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
