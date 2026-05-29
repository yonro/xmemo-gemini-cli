# XMemo memory for Gemini CLI

You have access to **XMemo**, the user's personal long-term memory service, exposed
through the `memory_os` MCP server. XMemo lets you remember facts, preferences,
decisions, and context across sessions and across every AI tool the user works with.

## When to store a memory
Proactively save durable, reusable information — not ephemeral chatter:
- Stable user preferences ("prefers TypeScript", "deploys via tags only").
- Project facts, conventions, architecture decisions, and commands that worked.
- Important outcomes, blockers, and follow-ups the user will want later.

Do **not** store secrets, tokens, passwords, or sensitive personal data.

## When to recall a memory
At the start of a task, or when the user references past work ("like we did before",
"remember when…"), search XMemo first to ground your answer in prior context.

## How to use the tools
- Use the XMemo memory tools to **search** before assuming, and to **add/update**
  memories when you learn something durable.
- Keep each memory concise, self-contained, and tagged with enough context that it
  is useful in a future, unrelated session.
- Prefer updating an existing memory over creating a near-duplicate.

XMemo is user-owned: the user can view, edit, and delete any memory at https://xmemo.dev.
