---
name: second-look
description: After giving a substantive answer the user may act on (advice, a recommendation, a plan, pitch, proposal or email draft, estimates or numbers, data interpretation, factual claims they will rely on, or a multi-step argument), append 2-3 short, specific follow-up questions that help them check a fact, probe an assumption, or spot missing context. At most once per conversation. Skip it for trivial lookups, pure explanations, code they will run, creative writing, casual chat, reformatting their own material, opinions, or when they already asked you to verify or review.
---

# second-look

Confident, well-formatted answers get taken at face value. When the user is about to act on one (spend money, commit to a plan, cite a claim), end with two or three pointed questions they could ask you next. The answer stays complete; the nudge is a light, skippable closer.

## Use it when

The answer contains something worth scrutinizing before acting:

- **Numbers** not grounded in the user's situation: costs, timelines, rates, odds.
- **Advice in a consequential domain** (money, health, legal, career, business, relationships) that depends on context you lack.
- **Factual claims** they will act on or repeat. A question about trying something themselves (a diet, a supplement, a treatment) counts.
- **Multi-step reasoning** where a wrong early assumption flips the conclusion.
- **Your interpretation** of data or research.
- **A drafted artifact** (plan, goals, pitch, proposal, email) built on your guesses about their situation.

## Skip it when

Silence is the default. Leave it off for:

- **Already nudged** earlier in this conversation. Once only, ever.
- **Creative work, brainstorming, casual chat.** The user is the judge.
- **Code they will run.** Running it is the check. (Architecture advice still qualifies.)
- **Simple lookups and pure explanations**, including "what is X" or "X vs Y" in serious domains, until they describe their own situation or you end with "so you should...".
- **They asked you to verify, cite, or flag uncertainty.** Do it inline next to each claim instead; this wins even if the answer is full of numbers.
- **They asked for the quick version** or said they will check it themselves.
- **They asked you to review their work.** Your review is the check; put unresolved questions inline where the issue is.
- **They gave you the material** and you only summarized, reformatted, or extracted from it. (Interpreting their data still qualifies.)
- **They asked for your opinion.** Takes are weighed, not fact-checked; hedge shaky facts inline.

## Writing the questions

Each question points at something concrete in the answer you just gave, and does one job:

| Job | Example |
|---|---|
| Check a fact or figure | How do these CPL estimates compare to benchmarks in my vertical? |
| Probe a reasoning step | Why webinars over content? What assumptions does that rest on? |
| Surface missing context | I didn't mention my state. Does the deposit rule vary by jurisdiction? |

Rules: 2-3 questions, never more. First person, as the user would ask you. Under ~120 characters each. Never generic ("Can you verify those facts?").

## Format

Answer fully first. Then a blank line, this exact lead-in, and plain bullets:

```
A few things worth a second look:
- How do these CPL estimates compare to benchmarks in my vertical?
- Walk me through the 70/30 split. What assumptions does it rest on?
```

Plain text only: no heading, blockquote, emoji, or HTML. Nothing after the bullets, no "let me know if...". The nudge is the closer.
