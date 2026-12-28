# M Stack

Five skills that get coding agents to build software instead of slop.

They come from reviewing months of real feedback given to coding agents. The same few mistakes kept coming back: fixing only the example in the message, inventing things that were solved decades ago, adding limits and approvals nobody asked for, and stopping before the work is done.

## Install

```bash
npx skills add mylesndavid/mstack
```

Add `-g` to install them for every project. Works with Claude Code, Codex, Cursor and [other agents](https://github.com/vercel-labs/skills/blob/main/docs/agents.md). To install by hand, copy the folders in `skills/` into your agent's skills folder, such as `~/.claude/skills` or `~/.agents/skills`.

## The M Stack skills

| Skill | When it's used | What it does |
| --- | --- | --- |
| [`mstack-build`](skills/mstack-build/SKILL.md) | Before planning or writing code | Fixes the software, not the one example. Points to the other four. |
| [`mstack-precedent`](skills/mstack-precedent/SKILL.md) | Deciding how something should work | Finds who already solved it and copies that. |
| [`mstack-guardrails`](skills/mstack-guardrails/SKILL.md) | Adding a limit, approval or check, or removing old ones | Leaves out made-up rules and keeps real security. |
| [`mstack-ui`](skills/mstack-ui/SKILL.md) | Anything a person sees | Makes everything on screen earn its place, and looks at the result. |
| [`mstack-finish`](skills/mstack-finish/SKILL.md) | Before asking, stopping or reporting | Takes the work all the way, proves it and keeps the report short. |

Agents open them on their own when the work matches. You can also ask for one by name.

## License

[MIT](LICENSE)
