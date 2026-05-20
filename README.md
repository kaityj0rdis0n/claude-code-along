# claude-code-along

A pair of [Claude Code](https://claude.com/claude-code) slash commands for *learning to code* — scaffolded, conversational walkthroughs, not solution-dumps or Socratic quizzes. Includes a one-time setup flow so the experience adapts to how you actually learn.

## What's in the box

- **`/teach-build`** — for building from scratch (new projects, learning by doing)
- **`/teach-debug`** — for fixing bugs in existing code
- **`/teach-setup`** — profiles your learning style and saves it

Both modes share a profile that controls how Claude responds.

## Quick start

```bash
git clone https://github.com/kaityj0rdis0n/claude-code-along.git
cd claude-code-along
cp commands/*.md ~/.claude/commands/
```

In any Claude Code session, run setup once:

```
/teach-setup
```

Then use teach mode whenever you want it:

```
/teach-build   # building from scratch
/teach-debug   # fixing bugs
```

Skipping `/teach-setup`? `/teach-build` and `/teach-debug` will run with sensible defaults and disclose what they're assuming up front. Run `/teach-setup` whenever you're ready to customize.

## How it adapts to you

`/teach-setup` walks you through 3 scenarios and 4 quick questions, then writes a profile to `~/.claude/teach-profile.md`. The profile controls 7 dimensions:

| Dimension | What it controls |
|---|---|
| `unit_of_change` | How much code is shown in one response — one line / next chunk / whole feature |
| `explanation_depth` | How deep bug walkthroughs go — full mechanism / brief / just the fix |
| `wrong_direction` | What happens when you're heading somewhere suboptimal — no judgment / flag / redirect |
| `comment_density` | Inline comments on code shown to you — heavy / light / none |
| `tone` | Preamble and encouragement — direct / warm / either |
| `framing` | Whether explanations lean on user experience or code mechanics |
| `best_practice_surfacing` | Whether idiomatic patterns get mentioned proactively |

Edit `~/.claude/teach-profile.md` directly to tweak by hand, or re-run `/teach-setup`. See [reference/teach-profile.template.md](reference/teach-profile.template.md) for the schema.

## What's baked in (not configurable)

- **Scaffolded conversation** — Claude narrates the mechanism, never quizzes you abstractly ("what do you think happens here?")
- **Explain *why*, not just *what*** — every change comes with the reasoning, tied to your code
- **No "while we're here" cleanups in debug mode** — bug fixes stay scoped
- **Smallest *right* fix in debug mode** — root cause, not the symptom

## Project-level overrides

Want a different style for one project? Drop a `.claude/commands/teach-build.md` (or `teach-debug.md`) in the project root — Claude Code uses the project version over the global one inside that project.

## Why this exists

Built while learning to code by [@kaityj0rdis0n](https://github.com/kaityj0rdis0n). Standard Claude interactions tend toward solution-dumps or abstract Socratic quizzes. Neither helps when you're trying to build understanding. This pair carves out a learning-focused mode with one consistent rule: walk through it together, narrate the mechanism, but don't make me do the cognitive work just to prove I can.

## License

[MIT](./LICENSE).
