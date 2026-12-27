# Portfolio Preflight

**The build passed. What did the recruiter see?**

[简体中文](README.zh-CN.md) · [Worked examples](EXAMPLES.md) · [Download ZIP](https://github.com/SebGuo/portfolio-preflight/archive/refs/heads/main.zip)

<a href="https://sebguo.github.io/agent-skills/media/caseforge-pro.mp4"><img width="64" height="64" src="https://sebguo.github.io/agent-skills/media/icons/caseforge-pro.png" alt="CaseForge Pro" title="CaseForge Pro"></a>

**[Watch 30s demos ↗](https://sebguo.github.io/agent-skills/#demo-caseforge-pro)**

> [!TIP]
> **[Try the free example](EXAMPLES.md)**  
> Turn approved project notes into a case study  
> **[View CaseForge Pro · $14.99](https://www.agensi.io/r/SEBASTIANXYGUO?to=/skills/caseforge-pro&utm_source=gh_preflight_en_caseforge1)**

Two GitHub portfolio review skills for testing dashboard links, checking build output and keeping audits within scope.

By [Sebastian Guo](https://sebguo.github.io/profile/) · [Skill guide](https://sebguo.github.io/agent-skills/#portfolio-preflight) · [LinkedIn](https://www.linkedin.com/in/sebastian-guo/)

> The README points to a dashboard. Build 42 passed. The public page still shows the title from build 41. Can I mark the site verified?

**Build 42 passed. The public page still shows the old title. Deployment remains unverified.**

Compare the source template, generated page, deployed revision and public URL. A stale title alone cannot identify the cause.

## Try one skill

```sh
npx skills add SebGuo/portfolio-preflight --skill github-portfolio-qa
```

Review the [instructions](skills/github-portfolio-qa/SKILL.md) before installing. The command uses the [Skills CLI](https://github.com/vercel-labs/skills). To try it manually, copy the selected folder to your project’s `.agents/skills/` or `.claude/skills/` directory. Start a new session and try the example above with fictional data.

## Choose by task

| Skill | Example request |
|---|---|
| [github-portfolio-qa](skills/github-portfolio-qa/SKILL.md) | Check whether the latest dashboard build reached the public page. |
| [workflow-isolation](skills/workflow-isolation/SKILL.md) | I cancelled the website changes. What can this CV audit still touch? |

## Verify your copy

Run `python3 tests/check.py` with Python 3.9+ to check files, links and [test cases](tests/routes.json) offline. Test model behaviour separately using the [examples](EXAMPLES.md).

[All skills](https://github.com/SebGuo/fintech-agent-skills) · [Resume Receipts](https://github.com/SebGuo/resume-receipts) · [Web3 to Fintech](https://github.com/SebGuo/web3-to-fintech) · [Skill Stress Test](https://github.com/SebGuo/skill-stress-test)

[Paired evaluation guide](tests/USAGE.md) · Includes bilingual prompts, boundary cases and release checksums.

I sell these tools and may earn a commission on qualifying purchases through my Agensi links.
