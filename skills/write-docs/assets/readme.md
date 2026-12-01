# README template

Based on the README template of [The Good Docs Project](https://thegooddocsproject.dev/). Replace
each `<...>` field with text that follows its rule. Delete a section marked *optional* when it does
not apply; keep every other section, in this order.

````markdown
<optional: logo image, then the badges (CI, version, license) on one line>

# <name of the repository or folder>

<optional: project URL and owner, one line>

## Table of contents

<optional, above 5 sections: one link per section>

## Project description

<2 or 3 sentences, one of: "With <name> you can <verb> <noun>.", "<name> helps you <verb> <noun>.", "Unlike <alternative>, <name> <verb> <noun>.">

<optional: a diagram of what it is and what it talks to, or a screenshot or demo of it in use>

## Who this project is for

This project is intended for <target reader> who wants to <reader's goal>.

## Project dependencies

Before using <name>, ensure you have:

- <tool and version, account or access>

## Instructions for using <name>

Get started with <name> by <the first action, starting with a verb>.

### Install <name>

1. <imperative action>

   ```sh
   <command>
   ```

   <the result that shows the step worked>

### Configure <name>

<optional: numbered steps, then a table `Setting | Default | Effect`, or a link to the reference doc when it has more than 10 rows>

### Run <name>

1. <imperative action, command and the result that shows it worked>

### Troubleshoot <name>

| Issue | Solution |
|---|---|
| <what the reader sees> | <the fix, or a link to the runbook section> |

## Contributing guidelines

<link to CONTRIBUTING.md; without one, the commands to build, test and lint, the same ones CI runs>

## Additional documentation

<links to the docs of this repository, grouped by type: tutorials, how-to, reference, explanation, runbooks, RFCs, ADRs; one line each on the reader need it serves>

## How to get help

<who maintains it and where to ask: issue tracker, chat channel>

## Terms of use

<name> is licensed under <link to the license file>.
````

- Every command is one the reader can paste: no `$` prompt, variables declared before use.
- A task with more than 10 steps, or that only some readers need, is a how-to that the section
  links.
