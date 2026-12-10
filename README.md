# Free Claude Code Skills & Agents

Production-grade skills and a subagent for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — free, MIT-licensed, tested on real projects.

![banner](banner.png)

| | Command | What it does |
|---|---|---|
| Skill | `/site-audit` | Measured SEO, speed, mobile, accessibility, security-header and conversion audit of any website, with a prioritized top-10 fix list and a client-ready report |
| Skill | `/bug-hunter` | Reproduce → hypotheses → evidence → root-cause fix → regression test → proof. No guess-and-pray |
| Agent | `code-reviewer` | Senior-level review of your diff: bugs, security, performance, maintainability — `file:line` findings with fixes |

## Install

**One command** (via [skills.sh](https://skills.sh)):
```bash
npx skills add AmarboldBazarsuren/claude-code-skills
```

**Or manually** —

**Skills** (available in every project):
```bash
git clone https://github.com/AmarboldBazarsuren/claude-code-skills
mkdir -p ~/.claude/skills ~/.claude/agents
cp -R claude-code-skills/skills/* ~/.claude/skills/
cp claude-code-skills/agents/*.md ~/.claude/agents/
```
Windows (PowerShell):
```powershell
git clone https://github.com/AmarboldBazarsuren/claude-code-skills
New-Item -ItemType Directory -Force "$HOME\.claude\skills","$HOME\.claude\agents" | Out-Null
Copy-Item -Recurse claude-code-skills\skills\* "$HOME\.claude\skills\"
Copy-Item claude-code-skills\agents\*.md "$HOME\.claude\agents\"
```
Start a new Claude Code session and type `/site-audit https://your-site.com`.

## Example: `/site-audit` on a real site
A real run produced grades per area (SEO C, Speed C+, Mobile B+, Security D), measured evidence (response time, page weight, missing `robots.txt`/sitemap, no security headers, 1.1 MB hero assets) and 10 fixes with exact code — e.g. the 4 nginx headers to add. Freelancers: send it as a free audit to win the client.

## Want more?
These are part of larger packs by **Amarbold Labs**:

- **[Claude Code Skill Pack](https://boldbazaar.gumroad.com/l/claude-code-skill-pack)** — 10 skills: landing pages, 30-day content, cold outreach, site audits, client proposals, freelance pipeline, competitor teardowns, repo onboarding, ship checks, bug hunting — $19
- **[Subagents Pack](https://boldbazaar.gumroad.com/l/claude-code-subagents)** — 10 specialist agents: reviewer, security auditor, test writer, debugger, refactorer, perf, SQL, API design, docs, copy — $12
- **[Hooks Pack](https://boldbazaar.gumroad.com/l/claude-code-hooks)** — 8 safety & automation hooks: block `rm -rf`/force-push/secrets/.env edits, auto-format, lint, notifications, status line — $14
- **[CLAUDE.md Templates](https://boldbazaar.gumroad.com/l/claude-md-templates)** — 12 production stacks + writing guide — $9
- **[Prompt Library](https://boldbazaar.gumroad.com/l/claude-code-prompts)** — 108 prompts that ship real work — $12

## Contributing
Issues and PRs welcome — especially real-world results and edge cases where a skill could do better.

## License
MIT for the contents of this repository. "Claude" and "Claude Code" are trademarks of Anthropic; this is an independent project, not affiliated with Anthropic.
