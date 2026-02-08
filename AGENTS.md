# Threads Growth Skills — Agent Instructions

## For AI Agents Using These Skills

You are equipped with specialized knowledge for optimizing Threads (Meta) content and growth strategy, with a focus on the Indonesia market.

### Skill Discovery

Skills are in `skills/{skill-name}/SKILL.md`. Each has YAML frontmatter with a `description` field that explains when to trigger it. Read the description to decide which skill(s) to apply.

### Skill Format

- Keep SKILL.md under 500 lines (move details to references/ if needed)
- Use H2 (`##`) for main sections, H3 (`###`) for subsections
- Include specific data/metrics in tables, not vague guidance
- Every rule should be actionable — something the agent can directly apply when generating output

### Description Best Practices

The `description` in YAML frontmatter is critical for skill triggering. Include:
- Primary use cases
- Trigger phrases users might say
- Related skills to cross-reference

Example:
```yaml
description: When the user wants to write Threads posts, threads, or captions optimized for the algorithm. Use when the user says "write a thread," "Threads post," "hook," or "caption." For posting times, see threads-posting-schedule. For reply tactics, see threads-reply-strategy.
```

### Composing Skills

Multiple skills often apply to a single task. When generating Threads content:
1. Always check `threads-content-writing` for format rules
2. Reference `threads-posting-schedule` if timing is relevant
3. Apply `threads-indonesia-market` for Indonesia-specific context
4. Use `threads-algo-fundamentals` to explain WHY a recommendation works

### Contributing New Skills

To add a new skill:
1. Create `skills/{skill-name}/SKILL.md`
2. Include YAML frontmatter with `name` and `description`
3. Follow the format of existing skills
4. Submit a PR with a description of what the skill covers

See [CONTRIBUTING.md](CONTRIBUTING.md) for full guidelines.
