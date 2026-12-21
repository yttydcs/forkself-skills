# ForkSelf Skills · 分身

Official skills for [ForkSelf](https://github.com/yttydcs/forkself). The core `$forkself` skill ships with the Node. This repository contains the optional workflows that the Controller can install and update.

| Skill | When to use it |
| --- | --- |
| [`$case-drive`](skills/case-drive/SKILL.md) | Ask sessions to share a task, track dependencies and send fixes back to the original reviewer. Start it explicitly. |
| [`$kb-curator`](skills/kb-curator/SKILL.md) | Build a project knowledge base from existing work, then keep it up to date as decisions change. |
| [`$team-management`](skills/team-management/SKILL.md) | Assign responsibilities and test whether reusable tools or changes to the workflow improve delivery. |
| [`$continuous-work`](skills/continuous-work/SKILL.md) | Schedule follow-ups, verify what has changed and stop when the assignment ends. |
| [`$large-scale`](skills/large-scale/SKILL.md) | Process a large backlog in pages and check coverage before closing it. |

> `$case-drive` Have one session add a save feature and another check that the player's inventory survives a reload.

## Updates

Set the Controller's `FORKSELF_OFFICIAL_SKILLS_REPO` to `https://github.com/yttydcs/forkself-skills` to use the [manifest](manifest.json) on `main`. On older Controllers the setting is `AI_BUILDER_OFFICIAL_SKILLS_REPO`. Update the configured URL if it still points to `ai-builder-skills`. Check the workspace's skill settings for local customizations and per-Node sync.

## 中文

平台基础技能 `$forkself` 随 Node 提供。需要分工、跟踪进度和复查时，在项目对话里明确调用 `$case-drive`。建立或整理知识库时，使用 `$kb-curator`。组织团队、验证可复用工具或改进分工可用 `$team-management`，安排长期维护可用 `$continuous-work`，处理大量任务可用 `$large-scale`。

> `$case-drive` 给游戏加个「继续游戏」按钮。让一个会话实现，另一个会话验证读档后背包里的道具有没有丢。

[工作台使用与安装](https://github.com/yttydcs/forkself/blob/main/README.zh-CN.md)
