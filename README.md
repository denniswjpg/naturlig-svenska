# naturlig-svenska

A Claude Skill that makes Swedish copy actually read like Swedish — not like translated English with the anglicisms scrubbed off.

Most LLM-produced Swedish is grammatically clean but structurally English. The sentences are correct, the words are right, but the rhythm, metaphors, section structure, and the underlying *thinking* are still English. Native readers feel it instantly even when they cannot pinpoint why. This skill fixes that — at the narrative level first, then at the technical layer.

## What it does

Activates whenever Claude is producing Swedish text — emails, landing pages, code comments, READMEs, commit messages, marketing copy, even short replies. It applies a five-step writing order: read the whole, summarize the story, mentally discard the original, rewrite from a Swedish narrator's instinct, and only then polish typography and word order.

It also catches the patterns that betray AI-produced Swedish:

- **Em-dash as glue** between two statements (an English habit; Swedish uses period or comma)
- **Stacked short parallel sentences** (`Snabbt. Enkelt. Svenskt.`)
- **Rule-of-three reflex** ("three things", "five reasons")
- **Mechanically translated metaphors** (`flytta nålen`, `låg-hängande frukt`, `räcka tillbaka tråden`)
- **English jargon** in consumer copy (`onboarding`, `churn`, `friction`, `pain point`)
- **Product personification** (`Jag lyssnar. Jag minns.`)
- **`Här är...`-openings** translated from *Here's what we do*

And enforces the technical rules:

- V2 word order with proper inversion
- Modal particles (`ju`, `väl`, `nog`) for natural rhythm
- `du`-address everywhere, never capitalized `Ni`
- Swedish typography: decimal comma, space before `%`, no Oxford comma, `1 500` not `1,500`, sentence-case headings (no Title Case)
- Compound words written together (`bilförsäkring`, not `bil försäkring`)
- Present-tense or `ska` for future, not the overused `kommer att`

## Who it's for

- Developers shipping Swedish-language products who don't want their UI copy to feel translated
- Writers and marketers using Claude for Swedish drafts
- Anyone whose Swedish output should pass for native and currently doesn't

## Installation

### Claude Code (user-level)

```bash
git clone https://github.com/denniswidehammar/naturlig-svenska.git ~/.claude/skills/naturlig-svenska
```

The skill auto-loads on next session. Trigger it implicitly by asking Claude for any Swedish output, or explicitly with `/naturlig-svenska`.

### Claude Code (project-level)

```bash
git clone https://github.com/denniswidehammar/naturlig-svenska.git .claude/skills/naturlig-svenska
```

### skills.sh

Search for `naturlig-svenska` in the registry and install via the standard skills.sh workflow.

### Manual

Drop `SKILL.md` into any directory Claude reads as a skill source. The frontmatter and body together are the skill — no build step, no dependencies.

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself — frontmatter + instructions Claude loads |
| `README.md` | This file — marketplace listing and human-readable overview |
| `LICENSE` | MIT |

## Philosophy

The skill is built around one principle: **författa, redigera inte** — *write from scratch, don't edit*. Editing an English draft into Swedish keeps the English thinking. Discarding the draft and re-narrating the idea as a Swedish writer would is the only thing that produces text that feels native.

Every rule in the skill exists because LLMs reflexively reach for the English pattern. The skill makes Claude pause, summarize the story, and rebuild — not just translate.

## Contributing

Issues and pull requests welcome. Particularly useful: new AI-tells you've spotted in the wild, missing anglicisms, or dialect/register notes (formal vs. casual, business vs. consumer).

## License

MIT — see [LICENSE](LICENSE).
