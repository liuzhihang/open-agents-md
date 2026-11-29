<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/wordmark-dark.svg">
    <img src="assets/readme/wordmark-light.svg" width="230" alt="Agents">
  </picture>
</h1>

<p align="center">Ready-to-use project instructions for Codex and Gemini CLI.</p>

<p align="center">
  <a href="README.md"><img alt="English README" src="https://img.shields.io/badge/English-455468?style=flat-square"></a>
  <a href="README.zh-CN.md"><img alt="简体中文 README" src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-455468?style=flat-square"></a>
  <a href="https://x.com/liuzhihangs"><img alt="X · @liuzhihangs" src="https://img.shields.io/badge/%40liuzhihangs-24292F?style=flat-square&amp;logo=x&amp;logoColor=white"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-755338?style=flat-square"></a>
</p>

## Profile directory

Open a language link to read the file, or [install with a prompt](#install-a-profile). On narrow screens, scroll the table sideways.

<table>
  <thead>
    <tr>
      <th nowrap>Profile & use case</th>
      <th nowrap>Core rules</th>
      <th nowrap>Markdown</th>
      <th nowrap>Agents</th>
      <th nowrap>Install</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Andrej Karpathy</strong><br>Bug fixes and small features</td>
      <td nowrap>State assumptions.<br>Choose the simplest fix.<br>Keep the diff focused.<br>Verify the result.</td>
      <td nowrap><a href="https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/andrej-karpathy/en/AGENTS.md">EN</a> · <a href="https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/andrej-karpathy/zh-CN/AGENTS.md">中文</a></td>
      <td nowrap>Codex<br>Gemini CLI</td>
      <td><a href="#install-karpathy">Guide</a></td>
    </tr>
    <tr>
      <td><strong>Philipp Schmid</strong><br>Multi-stage work and UI reviews</td>
      <td nowrap>Read on demand.<br>Keep each rule in one place.<br>Inspect the rendered UI.<br>Hand off verified decisions and paths.</td>
      <td nowrap><a href="https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/philipp-schmid/en/AGENTS.md">EN</a> · <a href="https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/philipp-schmid/zh-CN/AGENTS.md">中文</a></td>
      <td nowrap>Codex<br>Gemini CLI</td>
      <td><a href="#install-schmid">Guide</a></td>
    </tr>
  </tbody>
</table>

## Install a profile

Open the target project in your agent. Expand one guide and paste the prompt into your session.

<details>
<summary><a name="install-karpathy"></a><strong>Karpathy · Coding guidelines</strong></summary>

```text
Install the English Karpathy profile in this project from the attached file or this URL:
https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/andrej-karpathy/en/AGENTS.md
Use the active project-root instruction file for this client (Codex defaults to AGENTS.md, Gemini CLI to GEMINI.md).
If absent, copy the full file. If present, compare first and merge only missing, compatible rules.
Keep project commands, constraints, and source notices. Report the changed path and any conflicts.
```

</details>

<details>
<summary><a name="install-schmid"></a><strong>Schmid · Context management</strong></summary>

```text
Install the English Schmid profile in this project from the attached file or this URL:
https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/philipp-schmid/en/AGENTS.md
Use the active project-root instruction file for this client (Codex defaults to AGENTS.md, Gemini CLI to GEMINI.md).
If absent, copy the full file. If present, compare first and merge only missing, compatible rules.
Keep project commands, constraints, and source notices. Report the changed path and any conflicts.
```

</details>

<details>
<summary>Manual setup for Codex and Gemini CLI</summary>

Download one Markdown file from the directory. If the project already has instructions, review the diff and merge the rules you need. Keep existing commands and constraints.

- **Codex** reads `AGENTS.md` at the project root. A nonempty `AGENTS.override.md` in the same directory takes precedence. Start a new session after editing. [Codex guide](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- **Gemini CLI** reads `GEMINI.md` by default. Use the project's configured filename if it differs. Run `/memory reload`, then `/memory show` to inspect the loaded instructions. [Gemini CLI guide](https://geminicli.com/docs/cli/gemini-md/)

</details>

## Sources

- **Karpathy.** Multica distilled Karpathy's observations on AI coding into four principles. Both language editions retain the applicable MIT notice. [Karpathy on X](https://x.com/karpathy/status/2015883857489522876) · [Multica guidelines](https://github.com/multica-ai/andrej-karpathy-skills/blob/2c606141936f1eeef17fa3043a72095b4765b9c2/README.md#license)
- **Schmid.** An independent adaptation of Schmid's personal article. His examples put personal habits in user settings, project commands in the repository, and argument constraints in tool interfaces. His own `GEMINI.md` excerpt is in the article. This profile has no Google endorsement. [Schmid’s article](https://www.philschmid.de/gemini-4-neon-context-engineering)

<details>
<summary>Codila’s reference graphic · original post and image</summary>

Codila compiled several sources into this graphic. [Post on X](https://x.com/0xCodila/status/2126739772580208948) · [Full-size image](https://pbs.twimg.com/media/HYOFGmvWoAAQnIA.jpg?name=orig)

<a href="https://pbs.twimg.com/media/HYOFGmvWoAAQnIA.jpg?name=orig"><img src="https://pbs.twimg.com/media/HYOFGmvWoAAQnIA.jpg?name=small" width="280" alt="Codila’s graphic covering context rules, model notes and Skills"></a>

</details>

Original material in this repository is available under the [MIT License](LICENSE). Linked articles and images retain their original terms.
