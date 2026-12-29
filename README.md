# StoryScope Writer

Turn rough notes into a first draft of a post, newsletter, essay or email. This [Agent Skill](https://agentskills.io/) helps your writing agent decide what to lead with, what the evidence supports and where to stop.

> **Notes:** We put the delivery date in the subject line. Customers still asked when their orders would arrive. The date was when we shipped.
>
> **Example opening:** We put the shipping date in the subject line. Our customers wanted to know when the box would get there.

The example is fictional. The skill asks the agent to stick to your facts, preserve uncertainty and use your writing samples for voice. For a series, it can compare up to five recent pieces you provide or make available in the project.

## Install

With Node.js and the [Skills CLI](https://github.com/vercel-labs/skills), run this in your project and select your agent:

```sh
npx skills add Metatable-ai/storyscope-writer --skill storyscope-writer
```

To target specific agents, list the ones you use. Add `-g` for a user-wide installation.

```sh
npx skills add Metatable-ai/storyscope-writer --skill storyscope-writer -a claude-code opencode codex cursor
```

**Claude app:** Download [storyscope-writer.zip](https://github.com/Metatable-ai/storyscope-writer/releases/latest/download/storyscope-writer.zip) and upload the ZIP in Claude's Skills settings if custom skills are enabled.

**Manual install:** Unzip the same file. Copy the `storyscope-writer` folder into one location below. The final path should end in `storyscope-writer/SKILL.md`.

| Agent | Project directory |
| --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` |
| [OpenCode](https://opencode.ai/docs/skills/) | `.opencode/skills/` |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/` |
| [Cursor](https://cursor.com/docs/context/skills) | `.cursor/skills/` |

Other agents that support Agent Skills can use the same [skill folder](skills/storyscope-writer/). The skill itself is plain Markdown. It needs no scripts, services or API keys.

## Try it

In Claude Code use `/storyscope-writer`, in OpenCode use `@storyscope-writer`, or ask your agent by name:

```text
Use storyscope-writer to draft a 90-word update for store managers.
We tried Saturday deliveries at two stores in May. One wants to keep
them. The other needs a later slot. We don't have cost figures yet.
Ask managers to send their preferred times by Friday.
```

Check that the draft keeps the two stores' preferences separate, leaves cost savings open and makes the Friday request clear. Review facts and permissions before publishing. For a different voice, include a short sample and label it as style guidance.

## Research and scope

Jenna Russell, Rishanth Rajendhran, Chau Minh Pham, Mohit Iyyer and John Wieting studied narrative choices in 61,608 stories in [StoryScope: Investigating idiosyncrasies in AI fiction](https://arxiv.org/abs/2604.03136v6). One finding: narrators explicitly explained the theme in 77% of AI stories and 52% of human stories (§4.1).

We turned that observation into an editing question: if you cut the explanation, can the reader still reach the same conclusion with the same confidence?

This is an independent nonfiction adaptation by [Metatable](https://metatable.ai). The study examined fiction and did not evaluate this skill. The authors' research code is [here](https://github.com/jenna-russell/storyscope).

## Contributing

To report a writing problem, open an issue with anonymized notes, the draft and what you expected. Please leave out private material. For changes to the skill, try the prompt above and include a short before/after example in your pull request.

[MIT license](LICENSE) · Copyright 2026 Metatable
