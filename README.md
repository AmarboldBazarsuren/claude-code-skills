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

## Keep your agent from losing your work

**[Tengvori](https://github.com/AmarboldBazarsuren/tengvori)** is a local safety and recovery layer for Claude Code. It blocks commands that can't be undone (`git reset --hard`, recursive deletes of your home or project folder, force-push to main, `DROP TABLE`), keeps API keys out of source files, and saves a verified copy of files before the agent edits or deletes them, with one-command restore. Free core, no account: `npx github:AmarboldBazarsuren/tengvori init` · [tengvori.com](https://tengvori.com/?utm_source=github&utm_medium=readme&utm_campaign=claude-code-skills)

## Contributing
Issues and PRs welcome — especially real-world results and edge cases where a skill could do better.

## License
MIT for the contents of this repository. "Claude" and "Claude Code" are trademarks of Anthropic; this is an independent project, not affiliated with Anthropic.
