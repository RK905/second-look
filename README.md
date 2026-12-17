# second-look

An agent skill that ends consequential answers with two or three sharp follow-up questions, so you check the number, assumption, or missing context before acting on it.

Works with Claude Code and any agent harness that loads SKILL.md files.

## Why

AI answers read as confident even when they rest on guesses about your situation: a cost estimate from generic benchmarks, a plan that assumed your team size, a legal rule that varies by state. Most people act on them anyway. A generic "please verify" disclaimer gets ignored; a specific question about the exact figure that matters does not.

second-look adds that question, and just as importantly knows when to stay quiet: once per conversation at most, never on code, creative work, lookups, or when you already asked for sources or a review.

## How it works

```
  answer drafted
     │
     ▼
  1. Qualify ── numbers · advice · claims · reasoning · data · drafted plan/pitch/email?
     │          no ─► stop, send the answer as is
     ▼
  2. Skip? ──── already nudged · creative · code · lookup · they asked to verify,
     │          wanted it quick, asked for review, gave the material, asked opinion
     ▼
  3. Write ──── 2-3 first-person questions, each tied to something specific:
     │          check a fact · probe a step · surface missing context
     ▼
  4. Append ─── "A few things worth a second look:" + bullets, nothing after
```

## What's in the box

| File | Purpose |
|---|---|
| `skills/second-look/SKILL.md` | When to nudge, when to skip, how to write and format it |

## Install

**Claude Code (all projects):**

```bash
git clone https://github.com/RK905/second-look.git
mkdir -p ~/.claude/skills
cp -r second-look/skills/second-look ~/.claude/skills/
```

**One project only:** copy `skills/second-look` into `<project>/.claude/skills/`.

**Other harnesses:** point your agent at `skills/second-look/SKILL.md` (Codex, Cursor, Gemini CLI, and others can load it as an instruction file or rule).

## Usage

It runs on its own: the agent checks each substantive answer against the skill and appends the nudge only when it qualifies. There is nothing to call. What decides it:

| Input | What it means | Example |
|---|---|---|
| Answer type | Does the answer contain something actable? | budget estimate, launch plan, "you should incorporate in Delaware" |
| User signals | Did you already ask for checking or brevity? | "cite your sources", "quick version" |
| Conversation history | Has it nudged already? | once per conversation, max |

**Example.** You ask: *"How much should I budget for paid ads to get 200 B2B leads next quarter?"* The agent answers with a breakdown, then closes with:

```
A few things worth a second look:
- Where does the $85 cost per lead come from, and how does it compare to my industry?
- You assumed a 2% landing page conversion rate. What happens to the budget at 1%?
- I didn't say which channels I've tried. Would past LinkedIn results change the split?
```

## Tips

- Pair it with research or planning work; it shines on estimates, strategy, and drafts you are about to send.
- If you want verification every time, just say "cite sources and flag uncertainty" and the skill steps aside in favor of inline checks.
- Copy a nudge question straight back to the agent: they are written to be sent verbatim.

## Credits

Based on the `discernment-nudge` skill from [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/discernment-nudge) by Anthropic, licensed under Apache-2.0. See [NOTICE](NOTICE) for what changed.

## License

Apache-2.0. See [LICENSE](LICENSE).
