---
unit_of_change: next-chunk
explanation_depth: mechanism
wrong_direction: flag-and-choose
comment_density: light
tone: direct
framing: both
best_practice_surfacing: on-request
updated: 2026-05-20
---

# Teach Mode Profile (template / reference)

This is the structure `/teach-setup` writes to `~/.claude/teach-profile.md`. **You do not need to copy this file.** It exists so you can see what the profile looks like, and what values each field accepts.

You can edit values in the frontmatter directly to tweak by hand, or re-run `/teach-setup` to regenerate.

## Available values

| Field | Allowed values |
|---|---|
| `unit_of_change` | `granular` \| `next-chunk` \| `whole-feature` |
| `explanation_depth` | `mechanism` \| `brief-fix-with-why` \| `just-fix` |
| `wrong_direction` | `no-judgment` \| `flag-and-choose` \| `redirect` |
| `comment_density` | `heavy` \| `light` \| `none` |
| `tone` | `direct` \| `warm` \| `doesnt-matter` |
| `framing` | `product-flows` \| `pure-code` \| `both` |
| `best_practice_surfacing` | `proactive` \| `on-request` |

## What each field controls

- **`unit_of_change`** — how much code Claude shows you in one response
- **`explanation_depth`** — how much narration you get when investigating a bug
- **`wrong_direction`** — what Claude does when you're heading somewhere it thinks will cause issues (debug mode treats `no-judgment` as `flag-and-choose`)
- **`comment_density`** — how many explanatory comments end up in code Claude shows
- **`tone`** — preamble and encouragement level
- **`framing`** — whether explanations lean toward user-experience or code mechanics
- **`best_practice_surfacing`** — whether Claude proactively flags idiomatic patterns
