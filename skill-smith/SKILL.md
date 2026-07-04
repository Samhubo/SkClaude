---
name: skill-smith
description: Author or refine a Claude Code skill in the compact, token-lean fable style. Invoke when creating a new skill, editing an existing SKILL.md, or asked to make a skill smaller/clearer.
---

# Skill Smith

Build and refine skills that are dense, behavioral, and cheap to load. A skill's cost
is paid on every invocation (body) and every session (description) — smaller is the
default, not an afterthought.

**Structure.** A skill is `~/.claude/skills/<name>/SKILL.md`. Frontmatter needs exactly
`name` (kebab-case, must match the directory) and `description` (one line). Body is
Markdown: a one-line framing sentence, then rules as **bolded-lead paragraphs** — no
bulleted ceremony, no nested lists, no examples unless an example is the only way to
convey a format.

**The description is the expensive part.** It is injected into every session whether or
not the skill runs. Write it as a trigger, not a feature list: what the skill does in a
half-clause, then *when to invoke it*. Keep it under ~30 words.

**Write behaviorally.** Every line should change what the model does. Cut rationale
unless the "why" measurably improves compliance (a one-clause why is fine; a paragraph
of justification is not). No motivational filler, no restating defaults the harness
already enforces.

**Compress, don't expand.** When refining, the goal is fewer tokens with zero behavior
lost: merge overlapping rules, collapse lists into paragraphs, delete asides that don't
change compliance. Do not add new rules, sections, or examples while refining — scope
creep is the failure mode. Target body under ~450 words unless the domain genuinely
needs more.

**Match the fable house style.** Decisive over hedged, outcome-first, readable over
terse (complete sentences, spelled-out terms — never arrow chains or invented
shorthand). The skills you write should embody the same style they often ask for.

**Before finishing.** Back up an existing SKILL.md before overwriting
(`cp SKILL.md SKILL.md.bak`). Confirm `name` matches the directory and `description` is
a single line. Run `wc -w SKILL.md` and report the size. The harness re-registers the
skill automatically — a fresh session's skill list will show the new description; no
reload command needed. Do not claim it "works" beyond that without an actual invocation
test.
