# open-agents-md

[English guide](https://github.com/liuzhihang/open-agents-md/blob/main/README.md)

想让 Agent 改代码时少跑偏，选 **Karpathy**。想精简常驻规则、做好跨会话交接，选 **Schmid**。在目标项目里打开 Codex 或 Gemini CLI，复制所选配置下方的提示词即可。

| 客户端 | 项目指令文件 | 安装后怎么确认 |
| --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md) | 默认 `AGENTS.md`。同目录有非空的 `AGENTS.override.md` 时优先读取它。 | 在项目里开新会话，问「你加载了哪些项目指令？」 |
| [Gemini CLI](https://geminicli.com/docs/cli/gemini-md/) | 默认 `GEMINI.md`。若项目已配置其他文件名，沿用现有设置。 | 依次运行 `/memory reload` 和 `/memory show`。 |

## Karpathy · 把代码改在点上

- 动手前说清会影响方案的关键假设。
- 用能解决问题的最简单实现。
- 只改任务涉及的代码，保留已有改动。
- 修 Bug 先复现，改完重跑同一项检查。

[Karpathy 中文配置原文](https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/andrej-karpathy/zh-CN/AGENTS.md) · [GitHub 中文预览](https://github.com/liuzhihang/open-agents-md/blob/main/profiles/andrej-karpathy/zh-CN/AGENTS.md) · [English Markdown](https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/andrej-karpathy/en/AGENTS.md)

```text
请把附件或以下链接中的 Karpathy 中文配置安装到当前项目：
https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/andrej-karpathy/zh-CN/AGENTS.md
使用当前客户端在项目根目录读取的指令文件（Codex 默认 AGENTS.md，Gemini CLI 默认 GEMINI.md）。
文件不存在就完整复制；已有则先看差异，只合并缺少且不冲突的规则。
保留项目命令、约束和来源声明，最后告诉我修改的路径和遇到的冲突。
```

## Schmid · 决定哪些上下文值得留

- 按当前问题查资料，例如准备发布时再读发布指南。
- 一条规则只在一处维护。个人习惯放个人设置，测试命令放项目里，工具参数写进接口定义。
- 视觉任务要打开实际渲染结果，检查布局或动效。
- 换阶段时交接目标、已验证的决定和准确的文件路径。

[Schmid 中文配置原文](https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/philipp-schmid/zh-CN/AGENTS.md) · [GitHub 中文预览](https://github.com/liuzhihang/open-agents-md/blob/main/profiles/philipp-schmid/zh-CN/AGENTS.md) · [English Markdown](https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/philipp-schmid/en/AGENTS.md)

```text
请把附件或以下链接中的 Schmid 中文配置安装到当前项目：
https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/philipp-schmid/zh-CN/AGENTS.md
使用当前客户端在项目根目录读取的指令文件（Codex 默认 AGENTS.md，Gemini CLI 默认 GEMINI.md）。
文件不存在就完整复制；已有则先看差异，只合并缺少且不冲突的规则。
保留项目命令、约束和来源声明，最后告诉我修改的路径和遇到的冲突。
```

也可手动将配置原文保存为表中的项目文件名。已有文件先看 diff，只合并需要的规则。客户端不能联网时，把下载的文件和提示词一起发送即可。

## 来源与原图

- **Karpathy** 沿用旧仓库的双语正文，四条原则来自 Multica 对 Karpathy 观察的整理。文件保留适用的 MIT 许可声明。[Karpathy 的 X 原帖](https://x.com/karpathy/status/2015883857489522876) · [Multica 准则](https://github.com/multica-ai/andrej-karpathy-skills/blob/2c606141936f1eeef17fa3043a72095b4765b9c2/README.md#license) · [旧仓库双语版](https://github.com/liuzhihang/karpathy-agents-md/tree/396921a95c48ef0071f09e22482fe1414030d552)
- **Schmid** 是根据 Philipp 个人文章独立改编的配置。Codila 的图是另一份汇编。这里提供的模板与 Philipp 的原始 `GEMINI.md` 有别，也不代表 Google 官方。[Philipp 原文](https://www.philschmid.de/gemini-4-neon-context-engineering) · [Codila 的 X 原帖](https://x.com/0xCodila/status/2126739772580208948) · [查看高清原图](https://pbs.twimg.com/media/HYOFGmvWoAAQnIA.jpg?name=orig)

<details>
<summary>展开查看 Codila 的参考图</summary>

<a href="https://pbs.twimg.com/media/HYOFGmvWoAAQnIA.jpg?name=orig"><img src="https://pbs.twimg.com/media/HYOFGmvWoAAQnIA.jpg?name=small" width="280" alt="Codila 汇编的资料图，包含上下文建议、模型笔记和 Skills"></a>

</details>

## 验证情况

Codex CLI 0.172.0 的新会话已验证四份配置都能加载。中文提示词也已在 Codex 中验证新建和合并两种情况。Gemini CLI 的用法依据官方文档，尚未做客户端实测。小改动与页面渲染的对照结果见[首版实测记录](https://github.com/liuzhihang/open-agents-md/blob/d1700e2e097018d5abea049ec7b197b574f2312c/README.zh-CN.md#验证情况)。

本仓库自有内容的许可待定。
