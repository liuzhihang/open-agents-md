<h1 align="center">
  <a href="https://github.com/liuzhihang/open-agents-md/tree/main"><img src="assets/readme/clipboard-robot.png" width="64" height="64" align="absmiddle" alt=""> open-agents-md</a>
</h1>

<p align="center">My global Codex instructions, plus project profiles for Codex and Gemini CLI.</p>

<p align="center">
  <a href="README.md"><img alt="English README" src="https://img.shields.io/badge/English-455468?style=flat-square"></a>
  <a href="README.zh-CN.md"><img alt="简体中文 README" src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-455468?style=flat-square"></a>
  <a href="https://x.com/liuzhihangs"><img alt="X · @liuzhihangs" src="https://img.shields.io/badge/%40liuzhihangs-24292F?style=flat-square&amp;logo=x&amp;logoColor=white"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-755338?style=flat-square"></a>
</p>

## My global Codex instructions

[My AGENTS.md (Simplified Chinese)](profiles/liuzhihang/zh-CN/AGENTS.md) is what I use across projects. It builds on Karpathy’s four principles and adds spec-driven development, verification, and when and how I delegate to subagents. I’ll keep refining it as I use it.

To try it, review and merge the rules you want into `~/.codex/AGENTS.md` (or `$CODEX_HOME/AGENTS.md` if you use a custom Codex home). If a non-empty `AGENTS.override.md` is already active there, update that file instead. Start a new Codex session. Keep project-specific commands and constraints in the repository. [Codex guide](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

## Project profiles

Use the profiles below when you want instructions for one repository. Select a name to preview a profile, or expand the install prompt for the agent already running in that project.

<table>
  <thead>
    <tr>
      <th nowrap>Source</th>
      <th nowrap>Core rules</th>
      <th nowrap>Agents</th>
      <th nowrap>Install</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://github.com/liuzhihang/open-agents-md/blob/main/profiles/andrej-karpathy/en/AGENTS.md">Andrej Karpathy</a></td>
      <td nowrap>
        <ul>
          <li>State assumptions.</li>
          <li>Choose the simplest fix.</li>
          <li>Keep the diff focused.</li>
          <li>Verify the result.</li>
        </ul>
      </td>
      <td nowrap>Codex<br>Gemini CLI</td>
      <td>
        <details>
          <summary>Prompt</summary>

[Preview the English profile](https://github.com/liuzhihang/open-agents-md/blob/main/profiles/andrej-karpathy/en/AGENTS.md)

```text
Install this profile in exactly one project file for the client running this prompt
(AGENTS.md by default in Codex, GEMINI.md in Gemini CLI).
https://github.com/liuzhihang/open-agents-md/blob/main/profiles/andrej-karpathy/en/AGENTS.md
Copy it in full for a new file, or review the diff before merging
only missing, compatible rules into an existing file, preserving
project commands, constraints and source notices.
```

</details>
      </td>
    </tr>
    <tr>
      <td><a href="https://github.com/liuzhihang/open-agents-md/blob/main/profiles/philipp-schmid/en/AGENTS.md">Philipp Schmid</a></td>
      <td nowrap>
        <ul>
          <li>Read on demand.</li>
          <li>Keep each rule in one place.</li>
          <li>Inspect the rendered UI.</li>
          <li>Share verified decisions and paths.</li>
        </ul>
      </td>
      <td nowrap>Codex<br>Gemini CLI</td>
      <td>
        <details>
          <summary>Prompt</summary>

[Preview the English profile](https://github.com/liuzhihang/open-agents-md/blob/main/profiles/philipp-schmid/en/AGENTS.md)

```text
Install this profile in exactly one project file for the client running this prompt
(AGENTS.md by default in Codex, GEMINI.md in Gemini CLI).
https://github.com/liuzhihang/open-agents-md/blob/main/profiles/philipp-schmid/en/AGENTS.md
Copy it in full for a new file, or review the diff before merging
only missing, compatible rules into an existing file, preserving
project commands, constraints and source notices.
```

</details>
      </td>
    </tr>
  </tbody>
</table>

<details>
<summary>Manual project setup for Codex and Gemini CLI</summary>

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
