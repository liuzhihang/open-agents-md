<h1 align="center">
  <a href="https://github.com/liuzhihang/open-agents-md/tree/main"><img src="assets/readme/clipboard-robot.png" width="64" height="64" align="absmiddle" alt=""> open-agents-md</a>
</h1>

<p align="center">我的 Codex 全局配置，以及给 Codex 和 Gemini CLI 用的项目模板。</p>

<p align="center">
  <a href="README.md"><img alt="English README" src="https://img.shields.io/badge/English-455468?style=flat-square"></a>
  <a href="README.zh-CN.md"><img alt="简体中文 README" src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-455468?style=flat-square"></a>
  <a href="https://x.com/liuzhihangs"><img alt="X · @liuzhihangs" src="https://img.shields.io/badge/%40liuzhihangs-24292F?style=flat-square&amp;logo=x&amp;logoColor=white"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-755338?style=flat-square"></a>
</p>

## 配置目录

第一项是我的 Codex 全局配置，后两项是单个项目用的模板。

<table>
  <thead>
    <tr>
      <th nowrap>来源</th>
      <th nowrap>核心内容</th>
      <th nowrap>适用 Agent</th>
      <th nowrap>安装</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="profiles/liuzhihang/zh-CN/AGENTS.md">我的自用配置</a></td>
      <td>基于 Karpathy 的四条原则，补上 SDD、结果验证和多 Agent 协作。我会边用边改。</td>
      <td nowrap>Codex（全局）</td>
      <td>
        <details>
          <summary>全局配置方法</summary>

先看差异，再把需要的规则合入 Codex 的全局 `AGENTS.md`（默认 `~/.codex/AGENTS.md`）。如果设置了 `CODEX_HOME`，就用该目录；如已有非空的 `AGENTS.override.md`，它优先。修改后新开会话。[Codex 官方文档](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

</details>
      </td>
    </tr>
    <tr>
      <td><a href="https://github.com/liuzhihang/open-agents-md/blob/main/profiles/andrej-karpathy/en/AGENTS.md">Andrej Karpathy</a></td>
      <td nowrap>
        <ul>
          <li>动手前说清假设</li>
          <li>优先选简单实现</li>
          <li>只改与任务相关的代码</li>
          <li>按验收条件验证结果</li>
        </ul>
      </td>
      <td nowrap>Codex<br>Gemini CLI</td>
      <td>
        <details>
          <summary>提示词</summary>

[预览中文配置](https://github.com/liuzhihang/open-agents-md/blob/main/profiles/andrej-karpathy/zh-CN/AGENTS.md)

```text
请把这份配置装到当前项目，只写当前客户端使用的那一个指令文件（Codex 默认 AGENTS.md，Gemini CLI 默认 GEMINI.md）。
https://github.com/liuzhihang/open-agents-md/blob/main/profiles/andrej-karpathy/zh-CN/AGENTS.md
新建文件时完整复制，已有配置先看 diff，再合并缺少且不冲突的规则，保留项目命令、约束和来源声明。
```

</details>
      </td>
    </tr>
    <tr>
      <td><a href="https://github.com/liuzhihang/open-agents-md/blob/main/profiles/philipp-schmid/en/AGENTS.md">Philipp Schmid</a></td>
      <td nowrap>
        <ul>
          <li>需要时再查资料</li>
          <li>每条规则只写一次</li>
          <li>检查实际渲染结果</li>
          <li>交接已核实的决定和路径</li>
        </ul>
      </td>
      <td nowrap>Codex<br>Gemini CLI</td>
      <td>
        <details>
          <summary>提示词</summary>

[预览中文配置](https://github.com/liuzhihang/open-agents-md/blob/main/profiles/philipp-schmid/zh-CN/AGENTS.md)

```text
请把这份配置装到当前项目，只写当前客户端使用的那一个指令文件（Codex 默认 AGENTS.md，Gemini CLI 默认 GEMINI.md）。
https://github.com/liuzhihang/open-agents-md/blob/main/profiles/philipp-schmid/zh-CN/AGENTS.md
新建文件时完整复制，已有配置先看 diff，再合并缺少且不冲突的规则，保留项目命令、约束和来源声明。
```

</details>
      </td>
    </tr>
  </tbody>
</table>

<details>
<summary>手动配置单个项目</summary>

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
