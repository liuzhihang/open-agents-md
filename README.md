# open-agents-md

[简体中文使用说明](https://github.com/liuzhihang/open-agents-md/blob/main/README.zh-CN.md)

Choose **Karpathy** to keep code changes focused, or **Schmid** to decide what context to load and pass on. Open your target project in Codex or Gemini CLI and paste the prompt under your choice.

| Client | Project file | Check after installing |
| --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md) | `AGENTS.md` by default. A nonempty `AGENTS.override.md` in the same directory takes precedence. | Start a fresh session in the project and ask which instructions it loaded. |
| [Gemini CLI](https://geminicli.com/docs/cli/gemini-md/) | `GEMINI.md` by default. Follow the project’s configured filename if it differs. | Run `/memory reload`, then `/memory show`. |

## Karpathy · Make a focused code change

- State assumptions that could change the solution.
- Use the simplest implementation that meets the request.
- Keep the diff focused and preserve existing edits.
- Reproduce the failure, then rerun the same check after the fix.

[Karpathy English Markdown](https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/andrej-karpathy/en/AGENTS.md) · [GitHub preview](https://github.com/liuzhihang/open-agents-md/blob/main/profiles/andrej-karpathy/en/AGENTS.md) · [Karpathy 中文配置原文](https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/andrej-karpathy/zh-CN/AGENTS.md)

```text
Install the English Karpathy profile in this project from the attached file or this URL:
https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/andrej-karpathy/en/AGENTS.md
Use the active project-root instruction file for this client (Codex defaults to AGENTS.md, Gemini CLI to GEMINI.md).
If absent, copy the full file. If present, compare first and merge only missing, compatible rules.
Keep project commands, constraints, and source notices. Report the changed path and any conflicts.
```

## Schmid · Keep the right context

- Open the references the current task calls for.
- Keep each rule in one place. Personal preferences go in user settings, test commands in the project, and tool arguments in the tool schema.
- For visual work, render the result and inspect it before handing it over.
- When work changes phase, pass on the goal, verified decisions, and exact file paths.

[Schmid English Markdown](https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/philipp-schmid/en/AGENTS.md) · [GitHub preview](https://github.com/liuzhihang/open-agents-md/blob/main/profiles/philipp-schmid/en/AGENTS.md) · [Schmid 中文配置原文](https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/philipp-schmid/zh-CN/AGENTS.md)

```text
Install the English Schmid profile in this project from the attached file or this URL:
https://raw.githubusercontent.com/liuzhihang/open-agents-md/main/profiles/philipp-schmid/en/AGENTS.md
Use the active project-root instruction file for this client (Codex defaults to AGENTS.md, Gemini CLI to GEMINI.md).
If absent, copy the full file. If present, compare first and merge only missing, compatible rules.
Keep project commands, constraints, and source notices. Report the changed path and any conflicts.
```

For manual setup, save the linked Markdown under the project filename above. If that file exists, review the diff and merge only the rules you need. If your client is offline, attach the downloaded file with the prompt.

## Sources

- **Karpathy.** The four principles come from Multica’s reading of Karpathy’s observations. The files preserve the earlier project’s wording and the applicable MIT notice. [Karpathy on X](https://x.com/karpathy/status/2015883857489522876) · [Multica guidelines](https://github.com/multica-ai/andrej-karpathy-skills/blob/2c606141936f1eeef17fa3043a72095b4765b9c2/README.md#license) · [Earlier bilingual edition](https://github.com/liuzhihang/karpathy-agents-md/tree/396921a95c48ef0071f09e22482fe1414030d552)
- **Schmid.** This profile independently adapts his article. Codila’s graphic is a separate compilation. The profile is neither Schmid’s original `GEMINI.md` nor an official Google configuration. [Schmid’s article](https://www.philschmid.de/gemini-4-neon-context-engineering) · [Codila’s X post](https://x.com/0xCodila/status/2126739772580208948) · [Full-size original](https://pbs.twimg.com/media/HYOFGmvWoAAQnIA.jpg?name=orig)

<details>
<summary>Preview Codila’s reference graphic</summary>

<a href="https://pbs.twimg.com/media/HYOFGmvWoAAQnIA.jpg?name=orig"><img src="https://pbs.twimg.com/media/HYOFGmvWoAAQnIA.jpg?name=small" width="280" alt="Codila’s compilation of Schmid’s context advice, model notes and Skills"></a>

</details>

## Verification

Codex CLI 0.172.0 loaded all four files in fresh sessions. The Chinese prompts also passed fresh-install and merge checks in Codex. Gemini CLI setup follows its documentation and has not been tested here. For the task comparison and its limits, see the [original trial results](https://github.com/liuzhihang/open-agents-md/blob/d1700e2e097018d5abea049ec7b197b574f2312c/README.md#verification).

Licensing for this repository’s own material is still pending.
