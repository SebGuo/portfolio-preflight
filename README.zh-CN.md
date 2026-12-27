# Portfolio Preflight

**构建通过了，招聘方看到的是哪一版？**

[English](README.md) · [示例](EXAMPLES.md) · [下载 ZIP](https://github.com/SebGuo/portfolio-preflight/archive/refs/heads/main.zip)

<a href="https://sebguo.github.io/agent-skills/media/caseforge-pro.mp4"><img width="64" height="64" src="https://sebguo.github.io/agent-skills/media/icons/caseforge-pro.png" alt="CaseForge Pro" title="CaseForge Pro"></a>

**[观看 30 秒演示 ↗](https://sebguo.github.io/agent-skills/#demo-caseforge-pro)**

> [!TIP]
> **[免费查看案例](EXAMPLES.md)**  
> 把获准公开的项目资料整理成案例  
> **[查看 CaseForge Pro · $14.99](https://www.agensi.io/r/SEBASTIANXYGUO?to=/skills/caseforge-pro&utm_source=gh_preflight_zh_caseforge1)**

两项 GitHub 作品集审查技能，检查链接、构建结果与操作权限。

[Sebastian Guo](https://sebguo.github.io/zh/) 编写 · [技能目录与示例](https://sebguo.github.io/agent-skills/#portfolio-preflight) · [LinkedIn](https://www.linkedin.com/in/sebastian-guo/)

> README 指向看板。第 42 次构建已通过，线上标题却仍是第 41 版。能标记为验证通过吗？

**第 42 次构建通过。公开页面仍显示旧标题，部署结果待核实。**

依次核对源模板、生成页面、部署版本和公开网址。仅凭旧标题无法判断原因。

## 先试一项

```sh
npx skills add SebGuo/portfolio-preflight --skill github-portfolio-qa
```

安装前请阅读[技能指令](skills/github-portfolio-qa/SKILL.md)。上方命令使用 [Skills CLI](https://github.com/vercel-labs/skills)。也可以将对应文件夹复制到项目的 `.agents/skills/` 或 `.claude/skills/` 目录，在新会话中用虚构数据试跑上面的例子。

## 按任务选择

| 技能 | 请求示例 |
|---|---|
| [github-portfolio-qa](skills/github-portfolio-qa/SKILL.md) | 核查作品集链接、构建记录和线上看板 |
| [workflow-isolation](skills/workflow-isolation/SKILL.md) | 隔离不同项目的授权和取消指令 |

## 本地检查

使用 Python 3.9 或以上版本运行 `python3 tests/check.py`，离线检查文件、链接和[测试用例](tests/routes.json)。实际模型表现需用[示例](EXAMPLES.md)另行测试。

[全部技能](https://github.com/SebGuo/fintech-agent-skills) · [Resume Receipts](https://github.com/SebGuo/resume-receipts) · [Web3 to Fintech](https://github.com/SebGuo/web3-to-fintech) · [Skill Stress Test](https://github.com/SebGuo/skill-stress-test)

[配对评测说明](tests/USAGE.md) · 含中英文测试、边界案例及版本校验。

我销售这些工具，通过推广链接完成符合条件的购买时，我可能获得佣金。
