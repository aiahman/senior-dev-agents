# Senior Dev Agents

**An AI software team for Claude Code, designed like a real IT company.**

I built Senior Dev Agents to give myself a full dev team I can call on from one place: people who understand a tool, scope it, design it, build it, test it, secure it and ship it. It's organized into **12 departments, 16 team leads and 64 specialist agents**, backed by **139 skills, 15 named lead agents run by Ramon, and 10 reviewer agents**, and it installs into Claude Code as a single plugin.

![The full Senior Dev Agents org chart](docs/images/org-chart-full.png)

**[Explore the interactive org chart →](https://claude.ai/artifact/QkF4Phd7LoPu1F9aGTgXJU)** Click any department or agent to see its skills. A copy is in [`docs/org-chart.html`](docs/org-chart.html).

## Why I built it

AI coding tools are powerful, but out of the box they behave like one generalist. I wanted a team with clear roles and an order of work, so that:

- **Nothing gets built before it's understood and scoped.** Product, research and architecture come first.
- **Security is a department, not an afterthought.** Every change gets an application-security pass and an audit before release.
- **Every project starts from the same foundation.** A default tech stack, house rules and reviewers are shared across everything I build: websites, a SaaS tool, and mobile, desktop and web apps.

## How the team works

Work moves through the departments in build order. Each department has named leads, and each lead runs a group of specialist agents with their own skills.

| Stage | Departments |
|---|---|
| Understand and scope | Product & Business Analysis, Research & Discovery |
| Design | Solution Architecture, UX/UI Design |
| Build | Front End, Back End, Full Stack, Mobile |
| Prove and protect | QA & Testing, Cybersecurity |
| Ship | DevOps & Release |
| Oversee | Engineering Leadership (Senior Dev) |

<table>
<tr>
<td width="50%"><img src="docs/images/department-cybersecurity.png" alt="Cybersecurity department view"><br><sub>Each department has its own view. Cybersecurity has two leads and ten specialists.</sub></td>
<td width="50%"><img src="docs/images/agent-skills-panel.png" alt="Agent skills panel"><br><sub>Clicking a lead shows how to call them, their pipeline step and their skills.</sub></td>
</tr>
</table>

## The build pipeline: named leads, run by Ramon

![The build pipeline: Ramon runs the named leads stage by stage, with your OK at every arrow](docs/images/build-pipeline.png)

![The team](docs/avatars/team.png)

<sub>The leads are made-up characters; their headshots are AI-generated (Figma AI) and are not photos of real people.</sub>

Every lead on the org chart is a real agent you can call by name, with an avatar (in `docs/avatars/`; role-icon versions in `docs/avatars/icons/`) and a matching color in Claude Code, and Ramon Villareal (Head of Engineering) runs them in order. Say **"Ramon, build this"** (or "run the dev pipeline") for a full run, or call one lead directly, for example **"ask Miguel to review this design"** or `@angelica-security-audit-lead`.

```
1 Planning      Bea (research, if needed) → Paolo (requirements) → Andrea (plan)
2 Architecture  Miguel
3 Design        Camille (UX) → Joaquin (UI, plus a draft teaser)
4 Build         Patricia (front end) | Kristine (data, auth) → Rafael (back end) | Jasmine (mobile), side by side
                then Carlo joins them up
5 Testing       the reviewer agents → Mark Anthony
6 Security      Leandro (app security) → Angelica (audit)
7 DevOps        Jerome
```

| | Lead | Role | Agent |
|---|---|---|---|
| <img src="docs/avatars/ramon-head-of-engineering.png" width="40" alt=""> | Ramon Villareal | Head of Engineering, runs the pipeline | `ramon-head-of-engineering` (skill) |
| <img src="docs/avatars/bea-research-lead.png" width="40" alt=""> | Bea Villanueva | Research Lead | `bea-research-lead` |
| <img src="docs/avatars/paolo-business-analysis-lead.png" width="40" alt=""> | Paolo Reyes | Business Analysis Lead | `paolo-business-analysis-lead` |
| <img src="docs/avatars/andrea-product-lead.png" width="40" alt=""> | Andrea Dela Cruz | Product Lead | `andrea-product-lead` |
| <img src="docs/avatars/miguel-chief-architect.png" width="40" alt=""> | Miguel Bautista | Chief Architect | `miguel-chief-architect` |
| <img src="docs/avatars/camille-ux-design-lead.png" width="40" alt=""> | Camille Mendoza | UX Design Lead | `camille-ux-design-lead` |
| <img src="docs/avatars/joaquin-ui-design-lead.png" width="40" alt=""> | Joaquin Ramos | UI Design Lead | `joaquin-ui-design-lead` |
| <img src="docs/avatars/patricia-front-end-lead.png" width="40" alt=""> | Patricia Aquino | Front End Lead | `patricia-front-end-lead` |
| <img src="docs/avatars/kristine-data-auth-lead.png" width="40" alt=""> | Kristine Navarro | Data & Auth Lead | `kristine-data-auth-lead` |
| <img src="docs/avatars/rafael-back-end-lead.png" width="40" alt=""> | Rafael Garcia | Back End Lead | `rafael-back-end-lead` |
| <img src="docs/avatars/jasmine-mobile-lead.png" width="40" alt=""> | Jasmine Castillo | Mobile Lead | `jasmine-mobile-lead` |
| <img src="docs/avatars/carlo-full-stack-lead.png" width="40" alt=""> | Carlo Mercado | Full Stack Lead | `carlo-full-stack-lead` |
| <img src="docs/avatars/mark-anthony-qa-lead.png" width="40" alt=""> | Mark Anthony Torres | QA Lead | `mark-anthony-qa-lead` |
| <img src="docs/avatars/leandro-appsec-lead.png" width="40" alt=""> | Leandro Pascual | Application Security Lead | `leandro-appsec-lead` |
| <img src="docs/avatars/angelica-security-audit-lead.png" width="40" alt=""> | Angelica Domingo | Security Audit Lead | `angelica-security-audit-lead` |
| <img src="docs/avatars/jerome-devops-lead.png" width="40" alt=""> | Jerome Salazar | DevOps Lead | `jerome-devops-lead` |

- **Linked by handoff files.** Each lead writes a handoff to `docs/pipeline/` in your project (what was decided, what was built, what the next lead needs, open questions). The next lead reads every earlier file first.
- **You approve every stage.** After each stage Ramon shows a short summary with his own review and asks: approve, send back with notes, or stop. A run can stop and resume from `docs/pipeline/00-status.md`.
- **Build runs side by side.** Miguel writes the API contract first; Patricia, Kristine and Rafael, and Jasmine build against it at the same time, and Carlo joins the parts up.
- **Security runs all the way through.** Miguel writes the threat model, every build lead does a security pass on their own changes, and Leandro and Angelica audit before release.
- **Failures go back to their owner.** Failed tests or Critical/High findings go back to the lead who owns them, then testing and security run again. Only you can accept a risk.
- **A teaser before release.** After the design, Joaquin runs the `teaser` skill and writes `03-teaser.html` (a one-page preview with 3 to 5 key screens recreated in HTML, phone-friendly, light and dark) and `03-teaser-script.md` (a 30-second video script), for the people who will use the tool. Made-up data only, nothing beyond the approved design. Ramon checks it and shows it to you with the design; it's a draft until you review it, and work for an employer needs their OK before it goes in a public portfolio.
- **Nothing ships without your go.** Jerome prepares the release; the production deploy waits for your explicit OK.

## What I designed

- **The org structure:** 12 departments, 16 leads and 64 roles, each mapped to the skills that agent needs. See [`docs/team-hierarchy.md`](docs/team-hierarchy.md) and [`docs/team-skills-table.md`](docs/team-skills-table.md).
- **The default tech stack** every tool starts from: TypeScript; Cloudflare for hosting, edge and security; Next.js; Neon Postgres with Prisma; Better Auth; Stripe; Resend; Expo; Vitest and Playwright; GitHub Actions; and Sentry. It's matched to the skills the team actually has. See [`docs/default-tech-stack.md`](docs/default-tech-stack.md).
- **The house rules** in [`CLAUDE.md`](CLAUDE.md) and the `senior-dev-team` skill: scope before building, a security pass before release, small, safe changes, and nothing installed without approval.
- **The selection and safety review:** I evaluated dozens of open-source agent-skill repositories, kept the strongest and removed duplicates. I rejected anything that scraped social sites, reused browser logins, added tracking or ran hidden hooks. The team ships as plain skill files, with no hooks, MCP servers, settings changes or telemetry.
- **The packaging:** a Claude Code plugin with its own private marketplace, so one command installs the whole team on any machine.

## Install

In Claude Code, run:

```
/plugin marketplace add aiahman/senior-dev-agents
/plugin install senior-dev-agents@senior-dev-agents
```

Restart Claude Code. Skills appear as `senior-dev-agents:<skill>` (for example `senior-dev-agents:security-review`), and the agents appear in `/agents`. To update, run `/plugin marketplace update senior-dev-agents`.

While the repository is private, the computer needs GitHub access (`gh auth login`).

A few skills include scripts that run only when an agent uses that skill, and Claude Code asks before running them. The codeql and semgrep skills need those scanners installed. BMAD needs a one-time setup per project: ask for the `bmad` skill and it creates a `_bmad/` folder.

## Repository layout

| Path | What it is |
|---|---|
| `skills/` | 139 skills, including `senior-dev-team` (the team rules) and `ramon-head-of-engineering` (the pipeline orchestrator) |
| `agents/` | 15 named lead agents (the pipeline) and 10 reviewer and auditor agents |
| `.claude-plugin/` | Plugin and marketplace files |
| `docs/` | Org chart, skills table, tech stack and screenshots |
| `THIRD_PARTY_NOTICES.md`, `licenses/` | Credits and licenses for every skill source |

## Credits

The individual skills come from open-source projects, used under their licenses and credited in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). They include addyosmani/agent-skills, Trail of Bits, Cloudflare, BMAD Method, Expo, Stripe, Prisma, Neon, Resend, Hono, Inngest, obra/superpowers, mattpocock/skills, affaan-m/ECC, caveman, ui-ux-pro-max, REA and others. The team design, stack, rules, curation and packaging are my own work.
