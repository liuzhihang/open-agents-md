<h1 align="center"><img src="assets/readme/mark.png" alt="" width="52" height="52" align="absmiddle">&nbsp; open-agents-md</h1>

<p align="center">
  <a href="README.md"><img src="assets/readme/english.png" alt="English README" width="97" height="28"></a>
  <a href="README.zh-CN.md"><img src="assets/readme/zh-cn.png" alt="简体中文 README" width="109" height="28"></a>
</p>

<p align="center"><strong>Project instructions for Codex and Gemini CLI, ready to copy.</strong></p>

## Quick start

Open your project in Codex or Gemini CLI. Expand one profile below and paste its prompt into the session.

<details>
<summary><strong>Karpathy · Install coding guidelines</strong></summary>

```text
Install the English Karpathy profile in this project from the attached file or this URL:
https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/andrej-karpathy/en/AGENTS.md
Use the active project-root instruction file for this client (Codex defaults to AGENTS.md, Gemini CLI to GEMINI.md).
If absent, copy the full file. If present, compare first and merge only missing, compatible rules.
Keep project commands, constraints, and source notices. Report the changed path and any conflicts.
```

</details>

<details>
<summary><strong>Schmid · Install context guidelines</strong></summary>

```text
Install the English Schmid profile in this project from the attached file or this URL:
https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/philipp-schmid/en/AGENTS.md
Use the active project-root instruction file for this client (Codex defaults to AGENTS.md, Gemini CLI to GEMINI.md).
If absent, copy the full file. If present, compare first and merge only missing, compatible rules.
Keep project commands, constraints, and source notices. Report the changed path and any conflicts.
```

</details>

## Which profile fits?

| Andrej Karpathy · Code changes | Philipp Schmid · Context |
| --- | --- |
| State assumptions before editing. | Read references when the task needs them. |
| Use the simplest solution that works. | Maintain each rule in one place. |
| Limit the diff and preserve existing edits. | Open the render and inspect the layout or motion. |
| Reproduce the bug and rerun the failing check. | Hand off the goal, verified decisions, and file paths. |
| [English Markdown](https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/andrej-karpathy/en/AGENTS.md) · [Karpathy 中文原文](https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/andrej-karpathy/zh-CN/AGENTS.md) | [English Markdown](https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/philipp-schmid/en/AGENTS.md) · [Schmid 中文原文](https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/philipp-schmid/zh-CN/AGENTS.md) |

Preview on GitHub · [Karpathy](https://github.com/liuzhihang/open-agents-md/blob/main/profiles/andrej-karpathy/en/AGENTS.md) · [Schmid](https://github.com/liuzhihang/open-agents-md/blob/main/profiles/philipp-schmid/en/AGENTS.md)

## Project setup

- **Codex** reads `AGENTS.md` by default. A nonempty `AGENTS.override.md` in the same directory takes precedence. Start a fresh session and ask which files it loaded. [Codex guide](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- **Gemini CLI** reads `GEMINI.md` by default. Use the project’s configured filename if it differs. Run `/memory reload`, then `/memory show`. [Gemini CLI guide](https://geminicli.com/docs/cli/gemini-md/)

For a manual install, save the selected Markdown at the project root. If the file exists, review the diff and merge only the rules you need. For offline use, attach the downloaded file with the prompt.

## Sources

**Karpathy.** Multica organized Karpathy’s observations into four principles. This edition preserves the earlier bilingual text and its applicable MIT notice.

[Karpathy on X](https://x.com/karpathy/status/2015883857489522876) · [Multica guidelines](https://github.com/multica-ai/andrej-karpathy-skills/blob/2c606141936f1eeef17fa3043a72095b4765b9c2/README.md#license) · [Earlier bilingual edition](https://github.com/liuzhihang/karpathy-agents-md/tree/396921a95c48ef0071f09e22482fe1414030d552)

**Schmid.** This independent adaptation draws on Schmid’s article. He describes keeping personal habits in user instructions, test commands in the project, and tool arguments in the interface. Codila’s graphic is a separate compilation. The template is distinct from Schmid’s own `GEMINI.md` and carries no Google endorsement.

[Schmid’s article](https://www.philschmid.de/gemini-4-neon-context-engineering) · [Codila’s X post](https://x.com/0xCodila/status/2126739772580208948) · [Full-size original](https://pbs.twimg.com/media/HYOFGmvWoAAQnIA.jpg?name=orig)

<details>
<summary>Preview Codila’s reference graphic</summary>

<a href="https://pbs.twimg.com/media/HYOFGmvWoAAQnIA.jpg?name=orig"><img src="https://pbs.twimg.com/media/HYOFGmvWoAAQnIA.jpg?name=small" width="280" alt="Codila’s compilation of Schmid’s context advice, model notes and Skills"></a>

</details>

## Verification

Codex CLI 0.172.0 loaded all four files in fresh sessions. The Chinese prompts also passed fresh-install and merge checks in Codex. Gemini CLI setup follows its documentation and has not been tested here. For the task comparison and its limits, see the [original trial results](https://github.com/liuzhihang/open-agents-md/blob/d1700e2e097018d5abea049ec7b197b574f2312c/README.md#verification).

Licensing for this repository’s own material is still pending.
