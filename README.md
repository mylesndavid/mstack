# M Stack

Six skills that get coding agents to build software instead of slop, fast.

The most important part of building software is speed: getting from an idea to something real that people can see, learning from it, and going again. M Stack keeps agents in that loop.

The skills come from reviewing months of real feedback given to coding agents. The same few mistakes kept slowing things down: fixing only the example in the message, inventing things that were solved decades ago, adding limits and approvals nobody asked for, writing a test for everything, getting stuck engineering for its own sake, and stopping before the work is done.

## Install

```bash
npx skills add mylesndavid/mstack
```

Add `-g` to install them for every project. Works with Claude Code, Codex, Cursor and [other agents](https://github.com/vercel-labs/skills/blob/main/docs/agents.md). To install by hand, copy the folders in `skills/` into your agent's skills folder, such as `~/.claude/skills` or `~/.agents/skills`.

## The M Stack skills

| Skill | When it's used | What it does |
| --- | --- | --- |
| [`mstack-speed`](skills/mstack-speed/SKILL.md) | Starting something, getting stuck, or about to write or run tests | Gets something real in front of people quickly. Keeps tests to the few that matter and prunes the rest. |
| [`mstack-build`](skills/mstack-build/SKILL.md) | Before planning or writing code | Fixes the software, not the one example, and stays on the goal. Points to the other five. |
| [`mstack-precedent`](skills/mstack-precedent/SKILL.md) | Deciding how something should work | Finds who already solved it and copies that. |
| [`mstack-guardrails`](skills/mstack-guardrails/SKILL.md) | Adding a limit, approval or check, or removing old ones | Leaves out made-up rules and keeps real security. |
| [`mstack-ui`](skills/mstack-ui/SKILL.md) | Anything a person sees | Makes everything on screen earn its place, then looks at the result and times it. |
| [`mstack-finish`](skills/mstack-finish/SKILL.md) | Before asking, stopping or reporting | Takes the work all the way, proves it with real amounts of data and keeps the report short. |

Agents open them on their own when the work matches. You can also ask for one by name.

## Credits

The three kinds of test to prune in `mstack-speed` follow `prune-tests` from [caldoai/skills](https://github.com/caldoai/skills) (MIT).

## License

[MIT](LICENSE)
