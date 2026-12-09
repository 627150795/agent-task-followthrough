# Dot 长任务不漏跑 / Agent Task Follow-through

这是给 ChatGPT Dot 用的长任务跟进 Skill。它解决的是：项目看起来还在推进，但某条工作线交回第一批后，再也没人接下一批。

## 下载

- [下载 ZIP](https://github.com/627150795/agent-task-followthrough/archive/refs/heads/main.zip)，也可以在 GitHub 点 **Code → Download ZIP**。
- [查看 SKILL.md](agent-task-followthrough/SKILL.md) · [查看任务模板与验收自测](agent-task-followthrough/references/checklist.md)

## 在 Dot 里使用

1. 解压后保留 `agent-task-followthrough/` 文件夹。若你的 Dot 支持导入 Skill，以 `SKILL.md` 为入口；没有导入入口，就把 `SKILL.md` 正文交给 Dot，要求按它跟进指定项目。
2. 把现有项目清单交给 Dot，先用验收自测检查：正在跑的不重复启动、漏派的要接上、等确认的不越权。
3. 定时巡检要在 Dot 里单独设置和验证。下载、解压或提供正文都不会自动启用巡检，也不会自动授予任何权限。

这个公开仓库可用来保存和回看公开版的改动历史。不要在这里上传私人任务清单、全局私有规则、账户信息或项目原件。

## English

**Agent Task Follow-through is a skill designed specifically for ChatGPT Dot.** It helps Dot keep multi-step projects moving when one workstream finishes a batch but no one picks up the remaining work.

1. [Download the ZIP](https://github.com/627150795/agent-task-followthrough/archive/refs/heads/main.zip) and extract the `agent-task-followthrough/` folder.
2. If your Dot offers skill import, use [`SKILL.md`](agent-task-followthrough/SKILL.md) as the entry point. Otherwise, give Dot the text of that file and ask it to follow the workflow for a specific project. The skill text and checklist are in Chinese.
3. Share your existing project checklist. Try the [handoff test](agent-task-followthrough/references/checklist.md) on a small task first: keep active work running, pick up work that has been left idle, and leave decisions that need your approval to you.

Set up and verify scheduled checks separately in Dot. Downloading or sharing these files does not enable a schedule or grant permissions. This public repository keeps the history of public versions; do not upload private checklists, instructions, account details, or project files.
