# Threads Growth Skills

This repository contains 6 specialized skills for optimizing Threads content and growth strategy, focused on the Indonesia market.

## Skill Structure

Each skill lives in `skills/{skill-name}/SKILL.md` and follows a consistent format:
- YAML frontmatter with `name` and `description` (description is critical for skill discovery/triggering)
- Actionable knowledge organized with H2/H3 headings
- Data tables with specific metrics, not vague advice
- Clear rules the agent should follow when generating content

## Available Skills

| Skill | Trigger |
|-------|---------|
| `threads-algo-fundamentals` | Questions about how Threads ranking works, algorithm mechanics, signal weights |
| `threads-content-writing` | Writing Threads posts, threads, captions, hooks, or optimizing content format |
| `threads-posting-schedule` | When to post, content calendars, scheduling, timing optimization |
| `threads-reply-strategy` | Reply tactics, engagement strategy, community building, growth playbook |
| `threads-shadowban` | Shadowban detection, account recovery, penalty avoidance, edit/delete rules |
| `threads-indonesia-market` | Indonesia-specific context, WIB timing, bilingual strategy, affiliate marketing |

## Key Principles

1. **Every recommendation is data-backed** — metrics come from Buffer (700K+ posts), Meta Transparency Center, Adam Mosseri statements, and real Indonesian creator engagement data
2. **Indonesia-first** — all timing is WIB, content strategy accounts for bilingual audiences, market context is local
3. **Practical over theoretical** — skills contain rules and playbooks, not academic explanations
4. **Skills compose** — multiple skills often apply to one task (e.g., writing a post uses both `threads-content-writing` and `threads-posting-schedule`)

## When Multiple Skills Apply

For complex tasks, combine skills:
- "Write and schedule a week of Threads content" → `threads-content-writing` + `threads-posting-schedule`
- "Create a viral thread about AI for Indonesia" → `threads-content-writing` + `threads-indonesia-market` + `threads-algo-fundamentals`
- "My reach dropped, what do I do?" → `threads-shadowban` + `threads-algo-fundamentals`
