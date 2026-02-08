# Contributing to Threads Growth Skills

Thanks for your interest in contributing! Here's how to help.

## Adding a New Skill

1. Create a new folder under `skills/` with a descriptive kebab-case name (e.g., `threads-video-strategy`)
2. Add a `SKILL.md` file inside the folder
3. Include YAML frontmatter with `name` and `description`
4. Follow the format and conventions of existing skills
5. Submit a PR with a clear description of what the skill covers

## Improving an Existing Skill

1. Fork the repo
2. Make your changes to the relevant `SKILL.md`
3. Include data sources for any new claims or metrics
4. Submit a PR explaining what you changed and why

## Skill Format Guidelines

### YAML Frontmatter (Required)
```yaml
---
name: skill-name
description: When the user wants to [primary use case]. Also use when the user says "[trigger phrases]." For [related topic], see [other-skill-name].
---
```

### Description Best Practices
- Start with "When the user wants to..."
- Include natural trigger phrases users would say
- Cross-reference related skills
- Keep under 300 characters

### Content Guidelines
- Keep SKILL.md under 500 lines
- Use H2 (`##`) for main sections, H3 (`###`) for subsections
- Include specific data/metrics in tables, not vague advice
- Every recommendation should be actionable
- Cite data sources where possible
- End with a "When [doing X], ALWAYS:" section with clear rules for the agent

## Data Quality

- All metrics should have a source (platform statement, research study, or real engagement data)
- Mark confidence levels where data is inferred or extrapolated
- If a metric comes from a single source, note it
- Prefer primary sources (Meta, Mosseri statements) over secondary analysis

## Code of Conduct

Be helpful, be specific, back claims with data. That's it.
