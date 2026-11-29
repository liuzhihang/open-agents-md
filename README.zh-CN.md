<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/wordmark-dark.svg">
    <img src="assets/readme/wordmark-light.svg" width="230" alt="Agents">
  </picture>
</h1>

<p align="center">适用于 Codex 和 Gemini CLI 的项目指令，选一份即可使用。</p>

<p align="center">
  <a href="README.md"><img alt="English README" src="https://img.shields.io/badge/English-455468?style=flat-square"></a>
  <a href="README.zh-CN.md"><img alt="简体中文 README" src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-455468?style=flat-square"></a>
  <a href="https://x.com/liuzhihangs"><img alt="X · @liuzhihangs" src="https://img.shields.io/badge/%40liuzhihangs-24292F?style=flat-square&amp;logo=x&amp;logoColor=white"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-755338?style=flat-square"></a>
</p>

## 配置目录

点语言查看配置，或直接[用提示词安装](#安装到项目)。小屏可左右滑动表格。

<table>
  <thead>
    <tr>
      <th nowrap>配置与场景</th>
      <th nowrap>核心内容</th>
      <th nowrap>配置地址</th>
      <th nowrap>适用 Agent</th>
      <th nowrap>安装指南</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Andrej Karpathy</strong><br>修 Bug、加小功能</td>
      <td nowrap>动手前说清假设<br>优先选简单实现<br>只改与任务相关的代码<br>按验收条件验证结果</td>
      <td nowrap><a href="https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/andrej-karpathy/zh-CN/AGENTS.md">中文</a> · <a href="https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/andrej-karpathy/en/AGENTS.md">EN</a></td>
      <td nowrap>Codex<br>Gemini CLI</td>
      <td><a href="#install-karpathy">查看</a></td>
    </tr>
    <tr>
      <td><strong>Philipp Schmid</strong><br>多阶段任务、界面验收</td>
      <td nowrap>需要时再查资料<br>每条规则只写一次<br>检查实际渲染结果<br>交接已核实的决定和文件路径</td>
      <td nowrap><a href="https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/philipp-schmid/zh-CN/AGENTS.md">中文</a> · <a href="https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/philipp-schmid/en/AGENTS.md">EN</a></td>
      <td nowrap>Codex<br>Gemini CLI</td>
      <td><a href="#install-schmid">查看</a></td>
    </tr>
  </tbody>
</table>

## 安装到项目

在目标项目里打开 Agent，展开所选配置，把提示词复制到会话里。

<details>
<summary><a name="install-karpathy"></a><strong>Karpathy · 编码行为准则</strong></summary>

```text
请把附件或以下链接中的 Karpathy 中文配置安装到当前项目：
https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/andrej-karpathy/zh-CN/AGENTS.md
使用当前客户端在项目根目录读取的指令文件（Codex 默认 AGENTS.md，Gemini CLI 默认 GEMINI.md）。
文件不存在就完整复制；已有则先看差异，只合并缺少且不冲突的规则。
保留项目命令、约束和来源声明，最后告诉我修改的路径和遇到的冲突。
```

</details>

<details>
<summary><a name="install-schmid"></a><strong>Schmid · 上下文管理准则</strong></summary>

```text
请把附件或以下链接中的 Schmid 中文配置安装到当前项目：
https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/philipp-schmid/zh-CN/AGENTS.md
使用当前客户端在项目根目录读取的指令文件（Codex 默认 AGENTS.md，Gemini CLI 默认 GEMINI.md）。
文件不存在就完整复制；已有则先看差异，只合并缺少且不冲突的规则。
保留项目命令、约束和来源声明，最后告诉我修改的路径和遇到的冲突。
```

</details>

<details>
<summary>手动配置 Codex 或 Gemini CLI</summary>

从表中下载一份 Markdown 文件。项目已有指令时，先看 diff，只合并需要的规则，保留原有命令和约束。

- **Codex** 默认读取项目根目录的 `AGENTS.md`。同目录有非空的 `AGENTS.override.md` 时优先读取它。修改后新开会话。[Codex 文档](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- **Gemini CLI** 默认读取 `GEMINI.md`。项目自定义了文件名时，沿用已有设置。依次运行 `/memory reload` 和 `/memory show` 可查看已加载的指令。[Gemini CLI 文档](https://geminicli.com/docs/cli/gemini-md/)

</details>

## 来源

- **Karpathy** 的四条原则由 Multica 根据 Karpathy 对 AI 编码的观察整理。中英文配置都保留了适用的 MIT 声明。[Karpathy 的 X 原帖](https://x.com/karpathy/status/2015883857489522876) · [Multica 准则](https://github.com/multica-ai/andrej-karpathy-skills/blob/2c606141936f1eeef17fa3043a72095b4765b9c2/README.md#license)
- **Schmid** 配置独立改编自 Philipp 的个人文章。他把个人习惯放在用户设置里，项目命令留在仓库，参数约束写进工具接口。文章中可读到他自己的 `GEMINI.md` 片段。本配置未经 Google 官方背书。[Philipp 原文](https://www.philschmid.de/gemini-4-neon-context-engineering)

<details>
<summary>Codila 的参考图与 X 原帖</summary>

Codila 将多份资料汇编成了这张图。[X 原帖](https://x.com/0xCodila/status/2126739772580208948) · [查看高清原图](https://pbs.twimg.com/media/HYOFGmvWoAAQnIA.jpg?name=orig)

<a href="https://pbs.twimg.com/media/HYOFGmvWoAAQnIA.jpg?name=orig"><img src="https://pbs.twimg.com/media/HYOFGmvWoAAQnIA.jpg?name=small" width="280" alt="Codila 的资料汇编图，包含上下文规则、模型笔记和 Skills"></a>

</details>

本仓库的原创内容采用 [MIT 许可证](LICENSE)。所引用的文章与图片各自沿用原许可条件。
