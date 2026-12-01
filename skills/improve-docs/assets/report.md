# Report template

Replace each `<...>` field. Leave out the Map section outside audit and restructure mode, and the
Changes section in audit mode.

````markdown
## Map

| Path | Type | Reader need | Linked from |
|---|---|---|---|
| `<path>` | <tutorial, how-to, reference, explanation, mixed or outside> | <one line> | <paths, or none> |

## Findings

| Doc | Where | Finding | Fix |
|---|---|---|---|
| `<path>` | <heading, or line> | <the rule broken, in a few words> | <move to `<path>`, rewrite, visual, or other one-line fix> |

## Changes

- `<path>`: <one line on what changed>, <commit SHA, or uncommitted>

## Not rendered

- <visual>, <reason>
````

- Sort the findings by the order of step 5 of `SKILL.md`: moves first.
- One row per finding; a rule broken in several places of one doc is one row with each place.
