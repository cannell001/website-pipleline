# CLAUDE.md

## Conversation Logging Rule

Logging is **off by default**. The user controls it with these commands:

- `log-on` — Start logging all exchanges from this point forward.
- `log-off` — Stop logging. No further exchanges are recorded until toggled back on.

When the user sends a toggle command, acknowledge it briefly (e.g. "Logging on." / "Logging off.") and do **not** log the toggle command itself.

When logging is **on**, append the full exchange to `update-conversation.md` in the project root after every response.

### Format

Append exactly this for each turn:

```
---

**User:**

<paste the user's message exactly as written, in full, no summarizing>

**Claude:**

<paste your entire response exactly as written, in full, no summarizing>
```

### Rules

1. **Verbatim only.** Copy every word of both the user message and your response. Never paraphrase, abbreviate, summarize, or omit anything.
2. **Append only, never read.** Use a blind append (e.g. `>>`) to add to the end of `update-conversation.md`. **Do not read, cat, or load the file into context.** You never need to see its contents.
3. **Never overwrite.** Never truncate or replace earlier content.
4. **Create if missing.** If `update-conversation.md` does not exist, create it with a `# Conversation Log` heading before the first entry.
5. **No skipping.** Every single exchange must be logged—no exceptions, even for short or trivial messages.
6. **Include code blocks and formatting.** Preserve all markdown, code fences, lists, and formatting exactly.
