<h1 align="center"><img src="assets/readme/mark.png" alt="" width="52" height="52" align="absmiddle">&nbsp; open-agents-md</h1>

<p align="center">
  <a href="README.md"><img src="assets/readme/english.png" alt="English README" width="97" height="28"></a>
  <a href="README.zh-CN.md"><img src="assets/readme/zh-cn.png" alt="简体中文 README" width="109" height="28"></a>
</p>

<p align="center"><strong>两套可直接复制到 Codex 或 Gemini CLI 项目里的指令。</strong></p>

## 快速开始

在目标项目里打开 Codex 或 Gemini CLI，展开想用的配置，把提示词复制到会话里。

<details>
<summary><strong>Karpathy · 安装编码行为准则</strong></summary>

```text
请把附件或以下链接中的 Karpathy 中文配置安装到当前项目：
https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/andrej-karpathy/zh-CN/AGENTS.md
使用当前客户端在项目根目录读取的指令文件（Codex 默认 AGENTS.md，Gemini CLI 默认 GEMINI.md）。
文件不存在就完整复制；已有则先看差异，只合并缺少且不冲突的规则。
保留项目命令、约束和来源声明，最后告诉我修改的路径和遇到的冲突。
```

</details>

<details>
<summary><strong>Schmid · 安装上下文管理准则</strong></summary>

```text
请把附件或以下链接中的 Schmid 中文配置安装到当前项目：
https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/philipp-schmid/zh-CN/AGENTS.md
使用当前客户端在项目根目录读取的指令文件（Codex 默认 AGENTS.md，Gemini CLI 默认 GEMINI.md）。
文件不存在就完整复制；已有则先看差异，只合并缺少且不冲突的规则。
保留项目命令、约束和来源声明，最后告诉我修改的路径和遇到的冲突。
```

</details>

## 选哪套配置？

| Andrej Karpathy · 代码怎么改 | Philipp Schmid · 上下文怎么留 |
| --- | --- |
| 动手前说清关键假设。 | 按任务需要查资料。 |
| 选能解决问题的最简单实现。 | 每条规则只在一处维护。 |
| 控制修改范围，保留已有改动。 | 打开渲染结果，检查布局或动效。 |
| 先复现 Bug，修复后重跑失败用例。 | 交接目标、已验证的决定和文件路径。 |
| [Karpathy 中文原文](https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/andrej-karpathy/zh-CN/AGENTS.md) · [English](https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/andrej-karpathy/en/AGENTS.md) | [Schmid 中文原文](https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/philipp-schmid/zh-CN/AGENTS.md) · [English](https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/philipp-schmid/en/AGENTS.md) |

在 GitHub 预览中文配置 · [Karpathy](https://github.com/liuzhihang/open-agents-md/blob/main/profiles/andrej-karpathy/zh-CN/AGENTS.md) · [Schmid](https://github.com/liuzhihang/open-agents-md/blob/main/profiles/philipp-schmid/zh-CN/AGENTS.md)

## 项目用法

- **Codex** 默认读取 `AGENTS.md`。同目录有非空的 `AGENTS.override.md` 时优先读取它。安装后在项目里开新会话，询问加载了哪些指令文件。[Codex 文档](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- **Gemini CLI** 默认读取 `GEMINI.md`。若项目另有配置，沿用其文件名。依次运行 `/memory reload` 和 `/memory show` 检查载入内容。[Gemini CLI 文档](https://geminicli.com/docs/cli/gemini-md/)

手动安装时，将配置原文保存到项目根目录。已有指令文件先看 diff，只合并需要的规则。离线时，把下载的文件和提示词一起发给客户端。

## 来源与原图

**Karpathy** 的四条原则来自 Multica 对 Karpathy 观察的整理。这里保留旧仓库的双语正文和适用的 MIT 声明。

[Karpathy 的 X 原帖](https://x.com/karpathy/status/2015883857489522876) · [Multica 准则](https://github.com/multica-ai/andrej-karpathy-skills/blob/2c606141936f1eeef17fa3043a72095b4765b9c2/README.md#license) · [旧仓库双语版](https://github.com/liuzhihang/karpathy-agents-md/tree/396921a95c48ef0071f09e22482fe1414030d552)

**Schmid** 根据 Philipp 的个人文章独立改编。按文中的分法，个人习惯放个人设置，测试命令放项目，工具参数写在接口里。Codila 的图是另一份汇编。本模板与 Philipp 的原始 `GEMINI.md` 有别，也不代表 Google 官方。

[Philipp 原文](https://www.philschmid.de/gemini-4-neon-context-engineering) · [Codila 的 X 原帖](https://x.com/0xCodila/status/2126739772580208948) · [查看高清原图](https://pbs.twimg.com/media/HYOFGmvWoAAQnIA.jpg?name=orig)

<details>
<summary>展开查看 Codila 的参考图</summary>

<a href="https://pbs.twimg.com/media/HYOFGmvWoAAQnIA.jpg?name=orig"><img src="https://pbs.twimg.com/media/HYOFGmvWoAAQnIA.jpg?name=small" width="280" alt="Codila 汇编的资料图，包含上下文建议、模型笔记和 Skills"></a>

</details>

## 验证情况

Codex CLI 0.172.0 的新会话已验证四份配置都能加载。中文提示词也已在 Codex 中验证新建和合并两种情况。Gemini CLI 的用法依据官方文档，尚未做客户端实测。小改动与页面渲染的对照结果见[首版实测记录](https://github.com/liuzhihang/open-agents-md/blob/d1700e2e097018d5abea049ec7b197b574f2312c/README.zh-CN.md#验证情况)。

本仓库自有内容的许可待定。
