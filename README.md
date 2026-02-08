# Threads Growth Skills for Claude Code

Data-backed AI agent skills to crack the Threads algorithm for maximum virality. Built specifically for the **Indonesia market** with real engagement data, WIB timezone optimization, and bilingual content strategy.

Built by [Hanif](https://threads.net/@buildwithhanif) — founder of [AI For Productivity](https://aiforproductivity.com), who has trained 5,000+ Indonesian professionals on AI. Follow [@buildwithhanif](https://threads.net/@buildwithhanif) for daily Threads growth insights.

**Contributions welcome!** Found a way to improve a skill or have a new one to add? [Open a PR](#contributing).

## What are Skills?

Skills are markdown files that give AI agents specialized knowledge for specific tasks. Install these skills and your AI agent instantly knows how Threads ranking works, when to post for Indonesia audiences, how to structure threads for maximum completion, and how to trigger the algorithm's highest-value signals.

## Available Skills

| Skill | Description |
| --- | --- |
| [threads-algo-fundamentals](skills/threads-algo-fundamentals) | How Threads' AI ranking system actually works — the 3-stage pipeline, signal weights, velocity mechanics, and engagement multipliers that determine your reach |
| [threads-content-writing](skills/threads-content-writing) | Write algorithm-optimized posts and threads — character limits, hook formulas, the 5-7-3 thread structure, engagement checkpoints, media pairing, and link strategy |
| [threads-posting-schedule](skills/threads-posting-schedule) | Real engagement rate data from Jan–Dec 2025 for Indonesia — every time slot scored, tiered by performance, with a ready-to-use weekly content calendar template |
| [threads-reply-strategy](skills/threads-reply-strategy) | The highest-ROI growth lever on Threads — reply timing windows, the 3.2× nested reply multiplier, reply-first growth playbook, and conversation depth tactics |
| [threads-shadowban](skills/threads-shadowban) | 5-step shadowban detection checklist, recovery protocol with exact timelines, edit/delete rules, and things to avoid that trigger algorithmic penalties |
| [threads-indonesia-market](skills/threads-indonesia-market) | Indonesia-specific context — market size, user demographics, WIB peak hours, bilingual content strategy, Shopee affiliate integration, and cross-platform Instagram signals |

## Quick Start

### Option 1: CLI Install (Recommended)

```bash
# Install all skills
npx skills add buildwithhanif/threads-growth-skills

# Install specific skills
npx skills add buildwithhanif/threads-growth-skills --skill threads-content-writing threads-posting-schedule

# List available skills
npx skills add buildwithhanif/threads-growth-skills --list
```

### Option 2: Clone and Copy

```bash
git clone https://github.com/buildwithhanif/threads-growth-skills.git
cp -r threads-growth-skills/skills/* .claude/skills/
```

### Option 3: Git Submodule

```bash
git submodule add https://github.com/buildwithhanif/threads-growth-skills.git .claude/threads-growth-skills
```

### Option 4: Fork and Customize

1. Fork this repository
2. Customize skills for your niche/market
3. Clone your fork into your projects

## Usage

Once installed, just ask Claude Code to help with Threads tasks:

```
"Write a Threads post about AI productivity"
→ Uses threads-content-writing skill

"Create my weekly Threads posting schedule"
→ Uses threads-posting-schedule skill

"How does the Threads algorithm rank content?"
→ Uses threads-algo-fundamentals skill

"Help me plan my reply strategy for today's post"
→ Uses threads-reply-strategy skill

"I think I'm shadowbanned — help me check"
→ Uses threads-shadowban skill
```

## Skill Categories

### Algorithm & Strategy
- `threads-algo-fundamentals` — How ranking works under the hood
- `threads-indonesia-market` — Market context and regional optimization

### Content Creation
- `threads-content-writing` — Post and thread copywriting
- `threads-posting-schedule` — When to post for maximum reach

### Growth & Engagement
- `threads-reply-strategy` — Reply-based growth tactics
- `threads-shadowban` — Detection, recovery, and penalty avoidance

## Data Sources

These skills synthesize research from:

- **Meta Transparency Center** — Official Threads AI system documentation
- **Adam Mosseri statements** (2024–2025) — Direct platform guidance
- **Buffer analysis** — 700K+ Threads posts and 10.2M cross-platform posts
- **Real creator engagement data** — Jan–Dec 2025 heatmap from active Indonesian account
- **Jakpat Indonesia** — Mobile Entertainment & Social Media Trends H1 2024
- **DataReportal Digital 2025** — Indonesia social media statistics
- **Meta Creator Education Hub** — Official creator growth guidance

## Why Indonesia-Focused?

Indonesia is the **5th largest Threads market globally** (4.5% of web traffic). Most Threads growth advice is built for US/EU audiences and misses the WIB timezone windows, bilingual content dynamics, and local platform ecosystem (Shopee affiliates, Instagram cross-signals) that Indonesian creators need.

These skills fill that gap with real data.

## Contributing

Found a way to improve a skill? Have a new skill to suggest? PRs and issues welcome!

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Ideas for new skills:
- `threads-video-strategy` — Reels-to-Threads cross-posting optimization
- `threads-affiliate-marketing` — Shopee/Tokopedia affiliate link strategies
- `threads-brand-collab` — Brand partnership pitch templates
- `threads-analytics` — Performance tracking and metric interpretation

## License

[MIT](LICENSE) — Use these however you want.

---

**Want to go deeper?** Check out [AI For Productivity](https://aiforproductivity.com) for hands-on AI training, or follow [@buildwithhanif](https://threads.net/@buildwithhanif) on Threads.
