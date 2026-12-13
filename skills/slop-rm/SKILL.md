---
name: slop-rm
description: Edit or audit prose for AI-slop patterns, from filler phrases to narrative structure, while preserving the writer’s meaning, voice, cadence, specificity, and useful rough edges. Use when the user wants a draft clearer, more human, or less AI-sounding, or asks whether a piece of writing reads as AI slop.
---

# slop-rm

Make the minimum effective edit. Preserve the writer’s point and recognizable voice; do not replace distinctive prose with generic polish.

## Modes

- **Edit:** Return the complete edited draft and a short **What changed** section.
- **Detect:** Name each pattern, quote the affected line, and suggest a short fix. Do not rewrite, score the draft, or claim to identify AI authorship.

If no draft is provided, ask for it. Ask about audience, format, or intended effect only when the missing answer would materially change the edit.

## Editing rules

- Read the full draft before changing it.
- Preserve meaning, facts, uncertainty, humor, bluntness, digressions, and natural cadence.
- Do not invent claims, examples, statistics, quotes, sources, or opinions.
- Leave strong human sentences alone. Fix only repetition, errors, unclear structure, tangled sentences, and slop patterns.
- Prefer concrete facts, named actors, direct verbs, and active voice.
- Cut empty setup, qualifiers, jargon, abstract nouns, and inflated claims.
- Reorganize only when the existing order obscures the point; explain meaningful structural changes.
- Keep sentence and paragraph rhythm varied. Do not manufacture punchiness with fragments.

## Patterns to remove

- throat-clearing and faux-insight openings;
- binary contrasts, negative lists, rhetorical questions, and colon reveals;
- importance puffery, vague attribution, superficial `-ing` analysis, and fake-strong verbs;
- synonym cycling, robotic symmetry, stacked fragments, recap endings, and fake-profound kickers;
- decorative bold, emoji headings, excessive sections, bullets that should be prose, and clusters of em dashes;
- filler such as “it’s worth noting,” “at its core,” “in today’s world,” “delve,” “leverage,” “robust,” “transformative,” and similar business jargon;
- narrative over-determination: stated morals and lesson endings, emotions shown through stock body sensations, and vague allusions where the writer had a named book, brand, place, or person.

Preserve a flagged phrase when it carries real meaning or is part of the writer’s recognizable voice.

Structural tells survive word-level edits. In stories, essays, and personal posts, cut stated morals and stock body-emotion lines, and keep the writer's loose ends, mixed motives, and specific names. Flag a single tidy plot line, strict chronology, or missing specifics instead of inventing scenes, subplots, or references. See the Narrative Over-Determination section of [references/structures.md](references/structures.md).

For larger or ambiguous edits, consult:

- [references/phrases.md](references/phrases.md) for phrase-level patterns;
- [references/structures.md](references/structures.md) for structural patterns;
- [references/examples.md](references/examples.md) for before/after examples.

## Workflow

1. Identify the core point and a few voice signals to preserve.
2. For **Detect**, report evidence and stop.
3. For **Edit**, revise minimally and check the result against [eval.md](eval.md).
4. Fix failed checks, then return the full draft and **What changed**.
