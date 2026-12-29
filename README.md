# AI Agents Full Team

**Three Claude Code agents that take a web project from idea to tested: one designs it, one builds what is behind it, and one tries to break it.**

[![License: MIT](https://img.shields.io/badge/license-MIT-0b6b4f)](LICENSE) [![Stars](https://img.shields.io/github/stars/Alameh777/ai-agents-full-team?color=0b6b4f)](https://github.com/Alameh777/ai-agents-full-team/stargazers)

![AI Agents Full Team: frontend, then backend, then qa](assets/banner.svg)

One agent doing everything tends to forget half of it and approve its own work. Here each agent has one job and its own rules, and passes the project to the next one. The last one trusts nobody.

## Meet the team

| Step | Agent | What it does | What it hands over |
| --- | --- | --- | --- |
| 1 | [**frontend**](agents/frontend.md) | Interviews you, offers 10 design styles, and writes a plan of every screen and button. After your yes, it builds them all and clicks every button. Has a long list of banned "AI-looking" habits. | Working pages, and `docs/frontend-plan.md` with what the back end must provide |
| 2 | [**backend**](agents/backend.md) | Reads the front end control by control, shows you one plan with costs, then builds the database, login, APIs and connections. | A connected project and `docs/backend-plan.md` |
| 3 | [**qa**](agents/qa.md) | Uses the project like a customer, an attacker and a crowd. Fixes each problem and tests it again. | A "ready" or "not ready" verdict and `docs/qa-report.md` |

## Install

Three files, no dependencies. This makes the team available in all your projects.

**Mac or Linux**

```bash
mkdir -p ~/.claude/agents && for a in frontend backend qa; do curl -fsSL https://raw.githubusercontent.com/Alameh777/ai-agents-full-team/main/agents/$a.md -o ~/.claude/agents/$a.md; done
```

**Windows (PowerShell)**

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\agents" | Out-Null; foreach ($a in "frontend","backend","qa") { Invoke-WebRequest "https://raw.githubusercontent.com/Alameh777/ai-agents-full-team/main/agents/$a.md" -OutFile "$HOME\.claude\agents\$a.md" -UseBasicParsing }
```

Then start a new Claude Code session. If you already have agent files with these names, rename yours first, because this replaces them.

<details>
<summary>Other ways to install</summary>

**As a plugin**

```bash
claude plugin marketplace add Alameh777/ai-agents-full-team
claude plugin install ai-agents-full-team@ai-agents-full-team
```

**For one project only:** put the three files from [`agents`](agents) in `.claude/agents/` inside that project.

**Only one agent:** each has its own repository: [frontend-agent](https://github.com/Alameh777/frontend-agent), [backend-agent](https://github.com/Alameh777/backend-agent), [qa-agent](https://github.com/Alameh777/qa-agent).

</details>

## Use

Open your project's folder in Claude Code and go in order.

**1. Build the front end.** It asks a few questions, lets you pick a style, then shows you a plan and waits for your yes. When the pages are built, you look at them first, and then it runs the full test.

```text
Use the frontend agent to build a booking site for a dental clinic, with a dashboard for the staff.
```

**2. Build the back end.** It shows you a plan first and waits for your yes. When everything is built, you try it, and then it runs the full test.

```text
Use the backend agent to read the front end and plan the whole back end.
```

**3. Test everything**

```text
Use the qa agent to check the whole project. I expect 5,000 users.
```

Only need a landing page? Stop after step 1. The front end already runs on its own.

## What the team agrees on

- **Nothing is "done" until it was used.** Each agent tests its own work and tells you what it could not check.
- **Security is shared.** The back-end agent builds from a checklist of 15 topics. The QA agent attacks the project with the same checklist.
- **Built to grow.** Many copies of the app can run at once, and heavy use is tested with results before and after each fix.
- **Docker is your choice.** The agents ask once per project. If you say yes, the front-end agent sets it up, the back-end agent extends it, and the QA agent rebuilds it from scratch. If you say no, they skip it.
- **Arabic and English.** Real right-to-left layouts, typefaces and search, designed together from the first screen.
- **No invented facts.** No made-up reviews, client logos, numbers or test results.
- **You decide the risky things.** Deleting real data, spending money, going live and contacting real people always need your yes.

## Make it yours

Each agent is one readable file. They are set up for business products with many users, and content in Arabic and English. Change the section at the top of each file to match your own work, stack and languages.

## Good to know

- A full run through all three uses a lot of your Claude plan. Start with something small.
- Use the QA agent only on projects that you own or have permission to test.
- No test can prove that a system is "100% secure". For payments or sensitive data, get a professional security review before launch.
- Load tests on your computer show what is slow and what improved. A real server will give different numbers.
- This is a new project. If something goes wrong, [open an issue](https://github.com/Alameh777/ai-agents-full-team/issues) and say what you asked for and what happened.

## Credits

Created by [Alameh](https://github.com/Alameh777), built with Claude.

- Design rules adapted from [Hallmark](https://github.com/Nutlope/hallmark) (MIT).
- Security checklist rewritten and combined from [security-audit-skill](https://github.com/cloudflare/security-audit-skill) by Cloudflare (MIT) and [security-best-practices](https://github.com/openai/skills/tree/main/skills/.curated/security-best-practices) from openai/skills (Apache 2.0, copy in [`LICENSES`](LICENSES/Apache-2.0.txt)).

None of them is involved in or endorses this project.

## License

[MIT](LICENSE). Adapted parts keep their original licenses, which are noted at the bottom of each agent file.

If the team helps you, a star helps other people find it.
