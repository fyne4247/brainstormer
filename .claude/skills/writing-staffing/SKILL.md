---
name: writing-staffing
description: >
  Load before you hand story work to another agent: which agent takes which
  lane, which skills to tell it to load, which files to pass, how many lanes
  to run, and which model to run them on.
---

# Writing Staffing

Each agent loads its core skills from its own definition. Your brief adds the
rest: the lane, the extra skills to tell it to load ("load `/character-sim`"),
the files to pass (by path), what to leave ambiguous or unresolved, and which
parts of the plan are confirmed versus trials. `/story-context` has what each
kind of work needs.

No agent in this roster generates prose. The author writes; every dispatchable
agent below thinks, plans, evaluates, or organizes.

## How Many

Scale the number of agents to the size and stakes of the work: a short
transition needs little; a pivotal chapter earns more lanes. Each extra agent
costs tokens and a handoff that drops detail, so spawn one when it buys
something: lanes that run in parallel, a fresh reader or critic who hasn't
seen the conversation, or a voice that would blur in your own context.

## Model Selection

Match each lane's model to how hard and how important its work is: the
agent's default for ordinary work, a stronger one for a pivotal scene or a
hard call. Lanes that look at different angles, focus areas or characters are
**parallel lanes**, and the different prompts are what make them independent.

**Fan-out** is the exception: the same question and files sent to different
model families, for a high-stakes or disputed call where their different blind
spots are the point. A family is a provider: Opus, Sonnet and Haiku are one
family, so two Anthropic models add little diversity. Claude Code reaches only
Anthropic models, so here run a second pass with a different framing, or
suggest the author run the same brief in another provider's model.

## Dispatch Reference

### `critic`

Tell it to load: `prose-writing`, `scene-construction`, or `style-analysis`
for prose/voice focus; `shared-dao` for vocabulary checks.

Reference in prompt: assign a focus area (structure, character, voice, prose,
or continuity) from `/prose-critique`. Pass style files for voice
critique.

Run focus areas as parallel lanes scaled to what the passage risks: lighter
coverage for low-stakes transitions, broader coverage (and extra attention on
the dimension the scene's purpose rides on) for pivotal scenes.

Brief each round's lanes with the earlier critique reports on the same
chapter, so they can tell a recurring concern from a new one. Stop adding
rounds once critique hits diminishing returns or turns on taste; the author
decides what to act on.

### `editor`

Reference in prompt: name the edit level (editorial review, developmental,
line edit, copyedit, proofreading). Point to `/editorial-review` →
`resources/editorial-review.md` for the holistic pass, or the specific
edit-level resource.

Use when the draft needs a priority order across concerns. For depth on
one dimension, use `critic`.

### `continuity-checker`

Pass the draft plus canon files, timeline, character state, and vocab
files. More expensive than a critic with continuity focus — reads
broadly across the project. Use the critic for routine checks, the
continuity-checker for deep cross-project validation.

### `brainstormer`

Tell it to load: `character-sim` for character arcs.

Reference in prompt: point to `/brainstorming` for capture conventions.
Fan out on different *angles*, not the same angle. A few distinct
perspectives beat many instances of one. When an angle needs real-world
facts, dispatch `creative-researcher` first and pass its report.

### `outliner`

Tell it to load: `story-architecture` for arc/chapter/scene structure.

Outlining starts after direction is chosen — use `brainstormer` first.
The outliner's output guides the author's own drafting.

### `style-creator`

Pass sample chapters or existing style files. Point to
`/style-analysis` → resources for the analysis method.

### `reader-sim`

Tell it to load: `character-sim` when the reader persona is a specific
character type.

Reference in prompt: specify the reader persona and knowledge boundary
(what has this reader already read). Pass the draft.

Run after the author's revision settles, before the author moves on. A
scene can be technically clean and leave a reader cold.

### `book-club-reader`

Reference in prompt: one persona from `/book-club`'s axis-selection method
(target, opposite, or one of the two middle-grounds), plus its knowledge
boundary and its output path under
`work/critique-reports/<piece-slug>/READER-REPORTS/`. Pass the draft.

Always dispatch exactly 4 in parallel, one per persona from `/book-club`.
Cheaper cost tier than `reader-sim` — meant for fanning out several
personas at once, not for a single deep read. Readers never see each
other's output; muse synthesizes the discussion itself afterward, then
exports it to `work/critique-reports/<piece-slug>/BOOK-CLUB.md` per
`/book-club`'s export step.

### `creative-researcher`

Reference in prompt: the specific question, the story context it serves
(period, place, who the characters are), and what the story currently
assumes, so it can flag where the assumption is wrong. Returns a sourced
report saved to `work/research/`. Use it for facts, period texture and how
professions actually work; it never decides what fits the story.

### `character-sim`

Pass character state and voice/style files. Specify the scenario
or relationship to explore. Fan out for multi-character scenes.

### `chronicler`

Tell it to load: `writing-artifacts`, `writing-issues`, `story-context` for
fact-extraction conventions and kb layout.

Dispatch after the triggering event settles: chapter finalized, brainstorm
concluded, author decision made. Cheap and focused — keep its scope to fact
extraction into the kb.

## Effort Scaling

Scale critic coverage to stakes. Knowledge maintenance (chronicler) waits
until direction or chapters settle. Reader-sim runs after the author's own
revision converges.
