# Skills

Agent skills for the [skills.sh](https://skills.sh) ecosystem. Each skill is a self-contained set of instructions and references that AI coding agents load to handle specialized tasks.

## Available Skills

| Skill | Description |
|---|---|
| [gitbutler-cli](./skills/gitbutler-cli) | Use the GitButler CLI (`but`) for branching, committing, pushing, and PR operations in GitButler-managed repositories. Covers parallel branches, stacked branches, rubbing, conflict resolution, and forge integration. |
| [api-design](./skills/api-design) | Design high-leverage developer-facing APIs with strong ergonomics, composability, and long-term maintainability. Produces multiple candidate designs, tradeoff matrices, and implementation blueprints. |

## Installation

Install all skills:

```
npx skills add tomslutsky/skills
```

Or install individually:

```
npx skills add tomslutsky/skills/gitbutler-cli
npx skills add tomslutsky/skills/api-design
```

## Structure

```
skills/
├── api-design/
│   ├── SKILL.md
│   ├── evals/
│   └── references/
└── gitbutler-cli/
    ├── SKILL.md
    ├── evals/
    └── references/
```

Each skill folder contains:

- **SKILL.md** -- frontmatter (`name`, `description`) and the full instructions the agent follows
- **references/** -- supporting material the skill can consult during execution
- **evals/** -- test prompts and expected behaviors for validating skill quality
