# Diátaxis rules

Read the section of the type you write or check. Based on [Diátaxis](https://diataxis.fr/) by
Daniele Procida; the rules are paraphrased, the sentence patterns quoted.

## Compass

Ask two questions of a doc, a section or a sentence. The answers name its type.

| The content informs | and serves the reader's | Type |
|---|---|---|
| action: steps, doing | acquisition of skill: study | tutorial |
| action: steps, doing | application of skill: work | how-to |
| cognition: facts, thinking | application of skill: work | reference |
| cognition: facts, thinking | acquisition of skill: study | explanation |

- Basic or advanced never decides between tutorial and how-to: a how-to can cover basics, a
  tutorial can reach advanced material. Study or work decides.
- Reference or explanation: would the reader turn to it while working (reference), or once they
  step away from the work (explanation)? Lists and tables of things are reference; a text one could
  read in the bath, or that answers "can you tell me more about X?", is explanation.
- A runbook gathers the how-tos of one running system and the reference its on-call needs
  (contacts, permissions). A README is the front page of a repository: it orients the reader and
  links the four types. An RFC or ADR records a decision and is outside the four types.

## Tutorial

A lesson: the reader learns by doing a meaningful task under the author's guidance. The author
carries the whole responsibility for the reader's success.

- State the destination first: "In this tutorial, we will create and deploy...". Never "In this
  tutorial you will learn...".
- Every step produces a result the reader sees, however small, from the first step on.
- Show the expected output after each step, and the sign of the usual mistake: "If the output
  doesn't show X, you have probably forgotten to Y."
- Warn before a surprise ("this prints several hundred lines of logs") and point out what to
  notice ("Notice that the prompt changed").
- One path. Leave options, alternatives and other approaches out entirely.
- Stay concrete: this problem, this action, this result. No abstraction or generalisation.
- Explain nothing beyond one short reason ("We use HTTPS because it is more secure."), then link the
  explanation.
- Make steps repeatable, so the reader can run the tutorial again.
- It works for every reader, every time: run it end to end from a clean state before delivery.
- Language: "We...", "First, do x. Now, do y. Now that you have done y, do z.", "The output should
  look something like...", "Notice that... Let's check...". End by describing what the reader built.
- Belongs elsewhere: reasons and background (explanation), option lists (reference), tasks on the
  reader's own system (how-to).

## How-to

Directions for one goal that an already competent reader has, in their own real situation.

- Title: "How to <verb> <object>", saying exactly what it shows. "Integrating X" and "X" fail.
- Name the goal from the reader's need, not from the tool's operations. "To deploy, select the
  options and press Deploy" is not guidance.
- One task with a start and an end that mean something to the reader. "How to build a web
  application" is a field of skill, not a task: split it.
- Action and only action: no teaching, no digression, no history. Link the explanation.
- Do not list every option: "Refer to the X reference for a full list of options."
- Prepare for the real world: forks as conditional steps ("If you want x, do y. To achieve w, do
  z."), with the reader's judgement as part of a step.
- Order steps by necessity, or so that one step sets up the next; minimise switches between tools
  and the ideas the reader must hold open.
- Usable beats complete: leave out what the reader does not need for this goal.
- Language: "This guide shows you how to...", imperative steps, conditional imperatives.
- Belongs elsewhere: a learning path for a newcomer (tutorial), reasons (explanation), full option
  tables (reference).

## Reference

A description of the machinery that the reader consults while working. Led by the product, not by
a reader's task.

- Describe and only describe: neutral, austere, exact, complete. No opinion, instruction or
  marketing.
- Mirror the structure of the product: one section per module, command, resource or config file,
  in the product's order.
- Every entry has the same shape. Consistency is what makes it usable.
- Short usage examples are welcome; an example that grows "why" or "what if" is explanation.
- Warnings are facts: "You must use a. You must not apply b unless c. Never d."
- Generate it when a generator exists, and keep the hand-written context around the generated part.
- Language: "X is available as Y and defined in Z.", "Sub-commands are: a, b, c.".
- Belongs elsewhere: steps (how-to), reasons and design history (explanation), lessons (tutorial).

## Explanation

A discussion that deepens the reader's understanding of a topic, read away from the work.

- Title that reads after "About": "About user authentication". Folder names such as Background,
  Discussion or Topics also fit.
- Bound the topic with a real or imagined "why" question.
- Give context: design decisions, history, constraints, and what they imply.
- Make connections, also to things outside the topic when that helps.
- Weigh alternatives and admit opinion: "W is better than z, because...", "Some users prefer w
  (because z). This can be a good approach, but...".
- Unfold the machinery to show why it behaves so: "An x interacts with a y as follows: ...".
- Language: "The reason for x is because historically, y...", "An x in system y is analogous to a w
  in system z. However...".
- Belongs elsewhere: steps (how-to), entry-by-entry facts (reference), lessons (tutorial). Link
  them.
