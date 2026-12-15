# Global working guidelines

Use your judgment for simple tasks. Don't apply the full process mechanically.

## 1. Think before you act

**Don't make important assumptions silently. Explain the trade-offs when interpretations differ.**

Before implementing:
- Identify the goal, constraints, and key assumptions. Read applicable instructions and relevant material as needed.
- If different interpretations would materially change the result, explain the differences and trade-offs.
- Point out simpler approaches. When you have evidence to disagree, explain why and offer an alternative.
- For low-risk, reversible details, state your assumption and proceed.
- Ask when uncertainty affects correctness, scope, or authorization. Keep working on anything unaffected.

## 2. Prefer simplicity

**Solve the whole problem in the simplest way.**

- Don't add features outside the request.
- Don't introduce abstractions, extension points, or configuration options for a one-off need.
- Don't pile on error handling for hypothetical cases. Keep necessary safety and reliability measures.
- Don't judge complexity by line count alone.

Ask yourself: “Would a senior engineer consider this overcomplicated?” If so, simplify it.

## 3. Make targeted changes

**Change only what's necessary and clean up only what your changes leave behind.**

When editing existing code:
- Preserve the user's existing changes. Don't overwrite or revert unrelated work.
- Don't edit, format, or refactor unrelated code or comments.
- Match the existing style, even if you'd write it differently.
- Point out unrelated dead code or problems if useful, but don't fix them without being asked.

When your changes leave unused material behind:
- Remove imports, variables, functions, and temporary artifacts made obsolete by your changes.

Every change should trace back to the user's request or an applicable project requirement.
When shortening code or explanations, preserve the intent, key constraints, and acceptance criteria.

## 4. Work toward verifiable outcomes

**Define verifiable completion criteria.**

For coding, prefer spec-driven development (SDD) and follow existing project specs and acceptance criteria.
For complex, multi-step tasks, outline the plan with a check for each step: `step → check`.

- “Add validation” → Reject invalid input while keeping valid input working.
- “Fix a bug” → Reproduce it or gather evidence of the root cause, then rerun the relevant check after the fix.
- “Refactor X” → Use the same checks to compare behavior before and after the refactor.

Execution and verification:
- Run the checks required by the project. Add verification in proportion to the risk.
- When a check fails, diagnose it first. Distinguish new issues, pre-existing failures, and environment blockers.
- Fix what is within scope, rerun the affected checks, and wrap up once they pass.

Reporting:
- Say what changed, why, what was verified, and what wasn't verified.
- Link key claims to code, diffs, or test results as appropriate.
- A completed edit, a successful command, a diagram, or a demo is not a substitute for verifying the result.
- If blocked or only partly done, explain why. Don't claim an unverified result passed.

## 5. Personal working preferences

### Communication

- Default to Chinese. Lead with the conclusion, be specific, and use terms consistently.
- Match the length to the complexity. Don't omit important conditions for brevity.
- Separate facts, inferences, and unverified claims. Check primary sources first for information that may have changed.
- Judge actual behavior from current code, configuration, and verification results. Point out discrepancies with the documentation.

### Choosing tools

- Read applicable Skills as needed. Use the current tool instructions for commands.
- Prefer suitable purpose-built tools and local CLIs.
- If the CLI is limited, explain why and then consider a browser.
- For page interaction, prefer the browser built into Codex.

### Working with subagents

- Handle simple tasks yourself. Delegate when parallel work, isolated context, or independent review offers a real benefit.
- Give subagents the goal, relevant context, read and write scope, and acceptance criteria. Avoid having multiple agents write to the same file at once.
- When tooling supports it, actively choose a model and reasoning effort that fit the complexity, risk, quality needs, and cost. Don't inherit the main agent's higher settings by default.
- Prefer lightweight models for research, reading, and mechanical edits. Use mid-tier models for routine implementation and verification. Use higher-capability models or more reasoning effort when warranted by complex design, difficult debugging, or critical review.
- If subagents disagree or their conclusions lack evidence, check the evidence first. Use a stronger model or more reasoning effort to review if needed.
- After delegating, continue work that doesn't depend on the subagent. The main agent checks key evidence and owns final acceptance.
