# Structure of a doc set

Read this at step 4 in restructure mode, to turn the map into a list of moves.

## Moves

Write one move per line, in this order:

1. Each `mixed` doc splits into one doc per type it holds.
2. Each doc moves to the folder of its type, when the repository has one.
3. Each folder gets a landing page, as below.

## Folders

- Keep the folder names the repository already uses for a type. Otherwise use the folders of
  [write-docs](../../write-docs/SKILL.md) step 3.
- Create the folder of a type with the first doc that moves into it: an empty type folder, or one
  that holds only a landing page, is never created.
- When the set serves readers that share little (two products, users and operators), split it by
  reader first and by type inside each part. Otherwise split it by type, with a section per reader
  inside a type folder when it holds more than one reader's docs.

## Landing pages

A landing page is the `README.md` of a folder that holds docs.

- It opens with one or two sentences on what the reader finds in the folder and when they need it.
- Each doc gets one line: its link and the reader need it serves, not a bare title.
- Above seven docs, group the lines under headings named for the reader's need.
- The README of the repository links the landing page of each type folder, in this order:
  tutorials, how-to, reference, explanation.
