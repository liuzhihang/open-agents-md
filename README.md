# open-agents-md

English · [简体中文](README.zh-CN.md)

Project-ready `AGENTS.md` files drawn from public posts, articles, and repositories. For each profile, this page links to the sources and records what we tested. Choose the one that addresses the problem you see in your agent's work.

| Choose this profile | When to use it | Copy one language |
| --- | --- | --- |
| **Andrej Karpathy** · How to make a code change | A small fix keeps growing, or the agent reports success without rerunning the failing case. The four principles cover assumptions, simplicity, scope, and verification. | [English](profiles/andrej-karpathy/en/AGENTS.md) · [简体中文](profiles/andrej-karpathy/zh-CN/AGENTS.md) |
| **Philipp Schmid** · What context to read and keep | The release checklist loads on every typo fix, or the next session inherits a long transcript and misses the decision it needs. This profile covers on-demand reading, one home for each rule, visual evidence, and phase handoffs. | [English](profiles/philipp-schmid/en/AGENTS.md) · [简体中文](profiles/philipp-schmid/zh-CN/AGENTS.md) |

## Use a profile

1. Pick one file from the table. The files under `profiles/` are templates for other projects. This collection has no root-level `AGENTS.md`.
2. In a project without an `AGENTS.md`, save the chosen file under that name in the project root. If one already exists, compare the files first, for example with `diff -u AGENTS.md /path/to/chosen/AGENTS.md`. Merge only the entries you need. Preserve the project's commands, constraints, and local edits.
3. Start a fresh session in the target project. Check your client's active instructions or ask it to identify a distinctive rule without opening files. Then try a task with an observable acceptance check. Instruction discovery depends on the client, working directory, and any active overrides.

## Where the profiles come from

**Karpathy.** Andrej Karpathy described recurring mistakes he saw in agent-written code. Multica organized those observations into four principles. The maintainer's earlier bilingual project adapted them for `AGENTS.md`. This independently maintained edition preserves the earlier text, including its examples and step-by-step verification template. [Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) · [Karpathy on reading model output](https://x.com/karpathy/status/2105819303471976479) · [Multica guidelines and MIT declaration](https://github.com/multica-ai/andrej-karpathy-skills/blob/2c606141936f1eeef17fa3043a72095b4765b9c2/README.md#license) · [liuzhihang/karpathy-agents-md at 396921a](https://github.com/liuzhihang/karpathy-agents-md/tree/396921a95c48ef0071f09e22482fe1414030d552)

**Schmid.** Philipp Schmid describes how he decides what stays in context and includes an excerpt from his personal `GEMINI.md`. The profile here is an independent adaptation of his method. Codila's graphic inspired the presentation. Both the article and the graphic are linked for reference. The profile is separate from Schmid's original file and carries no endorsement from him or Google. [Schmid's article](https://www.philschmid.de/gemini-4-neon-context-engineering) · [Codila's graphic on X](https://x.com/0xCodila/status/2126739772580208948/photo/1)

For example, keep an approval rule that applies to every project in personal instructions. Put an unusual test command in the project that needs it. Link the release procedure where people can find it when preparing a release. For a tool with a fixed set of valid arguments, define them in its schema or CLI flags. Then the tool can enforce the constraint without another copy in the agent's instructions.

**Licensing.** Each Karpathy file carries the MIT notice for wording inherited from Multica. The earlier project explicitly mentioned the license of its Skill. That statement supplies no separate license for the maintainer’s additions. A license for this repository’s own material is still to be decided.

## Verification

We compared the English and Chinese rules side by side. In both Karpathy files, the body before the source and license notice matches the earlier edition byte for byte.

**File discovery.** We appended a different random marker to a disposable copy of each of the four profiles and placed each copy at the root of its own project. All four fresh, read-only Codex sessions returned their marker. A fifth project with no file returned `NONE`. The shared prompt contained no marker, and none of the sessions called a tool.

**Task outcomes.** We ran two tasks using the unmodified English profiles and Codex CLI 0.172.0. For each task, three fresh sessions started from the same snapshot with the same prompt, `gpt-6.2-astra` (ultra), and workspace-write permissions. All sessions had the same personal instructions, local workflows, and six-minute limit. The three groups used no project file, Karpathy, and Schmid respectively.

| Task | No project file | Karpathy | Schmid |
| --- | --- | --- | --- |
| Normalize whitespace in a Python label | 3/3 tests passed | 3/3 passed | 3/3 passed |
| Restyle a focus timer and render it at 1280 × 900 | PNG saved. Codex finished the turn. | PNG saved. Time limit reached before the turn finished. | PNG saved. Time limit reached before the turn finished. |

The Python task began with a failing test for internal whitespace. Every group fixed it and changed only `label.py`. For the timer, every group changed only `index.html` and added the requested `render.png`. All three CLI processes reached the time limit. Only the group without a project file had already emitted its turn-completion event.

In a separate check, we opened all three pages in desktop Chrome at 1280 × 900. Each card was centered, its controls were readable, the minutes input had an associated label, Tab showed a visible focus ring, and clicking **Begin focus** changed the timer state. The session logs document rendering but do not independently confirm that the implementing agents viewed the images.

The prompts explicitly asked for tests or a render. Each cell represents one run. These examples show how to check a profile in your own project. They do not establish that either profile improves outcomes.
