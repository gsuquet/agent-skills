---
name: improve-docs
description: Audit, improve or restructure existing docs for human readers the Diátaxis way - classify each part as tutorial, how-to, reference or explanation, find content of the wrong type and text a diagram can replace, then fix one thing at a time. Use when the user asks to audit, improve or restructure docs, or to apply Diátaxis to them. Not for writing a new doc.
metadata:
  version: 0.1.0
---

# Improve docs

Improve existing docs one small change at a time: assess a piece, decide the one change that
improves it most, make it, then assess again. Structure grows from the improved docs; it is never
imposed first.

## Steps

1. **Scope.** Pick the mode from the request. Done when the mode and its target are chosen.

   | The user asks to | Mode | Target |
   |---|---|---|
   | write a new doc | none: follow [write-docs](../write-docs/SKILL.md) and stop | |
   | audit, review or check docs | audit | the docs named, or the doc set |
   | improve or clean up one doc | improve | that doc |
   | reorganize or restructure docs, or improve a whole docs folder | restructure | the doc set |

   The doc set is every Markdown file under the folder the user names, or `docs/` and the README
   files of the repository. Text agents read (AGENTS.md, CLAUDE.md, a skill) is outside it: follow
   [write-for-agents](../write-for-agents/SKILL.md) for that text. When the team has its own docs
   structure or templates, they replace the ones of this skill.
2. **Map.** In audit and restructure mode, give each doc of the set one row:
   `Path | Type | Reader need | Linked from`. The type is the one the compass of
   [diataxis.md](../write-docs/references/diataxis.md#compass) gives for the whole doc, `mixed` when
   its sections have different types, or `outside` for an RFC, ADR or changelog, which this skill
   leaves as they are. Done when every doc has a row.
3. **Assess.** Assess the target doc; in audit and restructure mode, each `mixed` doc of the map
   first, then the others. For each doc:
   - give each section, and each paragraph whose type differs from its section, a type with the
     compass;
   - check the doc against every rule in the section of its type in
     [diataxis.md](../write-docs/references/diataxis.md), and against the Find step of
     [visuals.md](../write-docs/references/visuals.md);
   - check that each link to a doc of another type points to a doc that exists.

   Record one finding per broken rule, in the format of [assets/report.md](assets/report.md).
   Done when every section has a type and every rule a verdict.
4. **Report.** In audit mode, reply with [assets/report.md](assets/report.md) filled, and stop.
   In restructure mode, also read [references/structure.md](references/structure.md), write the
   list of moves it gives (one line each: what moves, from where, to where), show the map and the
   moves to the user, and wait for their go. Done when the reply is sent, or the user approved the
   moves.
5. **Decide.** Pick the one change that improves the doc most now, by this order: content of
   another type moves to a doc of that type and leaves a link; a title or a sentence that breaks
   the language of its type is rewritten; text a visual replaces becomes that visual; any other
   finding. Done when one change is picked.
6. **Change.** Make the change.
   - A move goes to the existing doc of that type and subject, or to a new doc written with
     [write-docs](../write-docs/SKILL.md). Update every link to the moved text: search the
     repository for the old path and heading anchor.
   - Run the readability gate of [write-docs](../write-docs/SKILL.md#readability) on each changed
     doc, with `--base <default branch>`.
   - When the user asked for commits, commit this one change alone.

   Done when the gate passes on each changed doc.
7. **Repeat.** Go back to step 3 on the same doc until it has no finding left, then, in restructure
   mode, take the next move or doc of the map. Stop earlier when the user set a limit. Done when no
   finding or move is left, or the limit is reached.
8. **Finish.** Reply with [assets/report.md](assets/report.md) filled: the changes made, the
   findings left, the visuals not rendered. Done when the reply is sent.

## Gotchas

- One change per cycle. A rewrite of a whole doc hides what changed and why: split it into moves
  and rewrites.
- A `mixed` doc is split into docs of one type each, never relabelled to the type of its largest
  part.
- Generated reference (`--help`, OpenAPI, terraform-docs) is fixed in its source and generated
  again, never edited in the output.
- Basic or advanced never decides between tutorial and how-to; study or work does.
