# slop-rm

An agent skill that removes AI slop from writing and keeps the writer's voice.

Most anti-slop skills work on words: banned phrases, binary contrasts, em dashes. slop-rm does that too, and adds a second layer for the structure of a story or essay. A 2026 study of 61,608 stories found that AI fiction can be told apart from human fiction by narrative structure alone, even after the AI phrasing has been edited out. slop-rm checks for those structural patterns as well.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills), for Claude Code, Codex, Cursor, and other agents:

```bash
npx skills add olehmell/slop-rm --skill slop-rm --global --yes
```

Or paste this into your coding agent:

```text
Install the slop-rm skill globally from https://github.com/olehmell/slop-rm
```

To install by hand, copy `skills/slop-rm/` into `~/.claude/skills/` (Claude Code) or your agent's skills folder.

## Use

Edit a draft:

```text
/slop-rm (your draft)
```

You get the full edited draft and a short **What changed** list. The skill makes the smallest edit that fixes the draft and keeps your vocabulary, humor, bluntness, and honest uncertainty.

Audit a draft without rewriting it:

```text
/slop-rm is this slop? (your draft)
```

You get each pattern it found, the quoted line, and a short fix. It does not score the draft or guess whether AI wrote it.

## What it catches

**Phrases.** Throat-clearing openers ("Here's the thing"), emphasis crutches ("Let that sink in"), business jargon ("lean into", "navigate"), empty adverbs, meta-commentary, and vague declaratives ("The stakes are high").

**Sentence structures.** Binary contrasts ("It's not X. It's Y."), negative listing, colon reveals, dramatic fragments, rhetorical setups, false agency ("the data tells us"), passive voice, synonym cycling, and fake-profound endings.

**Narrative structure.** Patterns that survive word-level editing, with rates from the StoryScope study (AI vs. human fiction):

| Pattern | AI | Human |
|---|---|---|
| Narrator states the theme or lesson | 77% | 52% |
| Emotion shown through stock body sensations ("her chest tightened") | 81% | 38% |
| Story has no subplot | 79% | 57% |
| Protagonist resolves everything alone | 69% | 46% |
| Names real books, brands, or places | 24% | 47% |
| Protagonist is morally ambivalent | 38% | 59% |

slop-rm cuts stated morals and stock body-emotion lines. For structural gaps, such as a single plot line, strict chronology, or a missing name, it flags the issue and leaves the fix to you. It never invents scenes, subplots, or references.

The study measured fiction of about 5,000 words. The narrative checks matter most for stories, essays, case studies, and personal posts, and less for short or technical copy.

## What's inside

```text
skills/slop-rm/
├── SKILL.md                  # editing rules, modes, and workflow
├── eval.md                   # checks the skill runs on its own edit
└── references/
    ├── phrases.md            # phrase-level patterns
    ├── structures.md         # sentence and narrative patterns
    └── examples.md           # before/after edits
```

## Credits

slop-rm combines three sources:

- **[stop-slop](https://github.com/hardikpandya/stop-slop)** by [Hardik Pandya](https://hvpandya.com) (MIT). The phrase and structure catalogs in `references/` started here.
- **[no-ai-slop](https://github.com/petergyang/no-ai-slop)** by [Peter Yang](https://creatoreconomy.so) (MIT). The voice-preserving edit rules, the Edit and Detect modes, and the self-check in `eval.md` follow his skill.
- **StoryScope: Investigating idiosyncrasies in AI fiction** by Jenna Russell, Rishanth Rajendhran, Chau Minh Pham, Mohit Iyyer (University of Maryland), and John Wieting (Google DeepMind), COLM 2026. [arXiv:2604.03136](https://arxiv.org/abs/2604.03136). The narrative-structure patterns and their rates come from this paper. I found it through Ryan Levesque's essay [The Shape of Enshittification](https://open.substack.com/pub/thedigitalcontrarian/p/the-shape-of-enshittification-104).

## License

MIT. See [LICENSE](LICENSE), which keeps the original copyright notices.
