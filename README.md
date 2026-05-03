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

This repo ships in two formats from one source. Pick whichever your workflow uses.

### Option 1 — skills.sh (recommended for Claude Code, Codex, Cursor, OpenCode)

```bash
# Install globally
npx skills add denniswjpg/naturlig-svenska -g

# Or install into the current project
npx skills add denniswjpg/naturlig-svenska
```

Works with Claude Code, Codex, Cursor, OpenCode and 50+ other agents via the [`skills` CLI](https://github.com/vercel-labs/skills). The skill auto-loads on next session and triggers whenever you ask Claude for Swedish output.

### Option 2 — Claude Code Plugin Marketplace (official)

From inside Claude Code:

```text
/plugin marketplace add denniswjpg/naturlig-svenska
/plugin install naturlig-svenska@denniswjpg
```

Versioned via the manifest, auto-updates on `/plugin marketplace update`. Skill is namespaced as `/naturlig-svenska:naturlig-svenska` for explicit invocation, but Claude triggers it automatically based on context.

### Option 3 — Manual

Clone or copy `skills/naturlig-svenska/` into any directory Claude reads as a skill source (`~/.claude/skills/`, `.claude/skills/`, or similar):

```bash
git clone https://github.com/denniswjpg/naturlig-svenska.git
cp -r naturlig-svenska/skills/naturlig-svenska ~/.claude/skills/
```

The frontmatter and body of `SKILL.md` together are the skill — no build step, no dependencies.

## Files

| Path | Purpose |
|---|---|
| `skills/naturlig-svenska/SKILL.md` | The skill itself — frontmatter + instructions Claude loads |
| `.claude-plugin/plugin.json` | Plugin manifest for the Claude Code Plugin Marketplace |
| `.claude-plugin/marketplace.json` | Marketplace catalog (this repo doubles as a one-plugin marketplace) |
| `README.md` | This file — listing and human-readable overview |
| `LICENSE` | Apache-2.0 |

## Philosophy

The skill is built around one principle: **författa, redigera inte** — *write from scratch, don't edit*. Editing an English draft into Swedish keeps the English thinking. Discarding the draft and re-narrating the idea as a Swedish writer would is the only thing that produces text that feels native.

Every rule in the skill exists because LLMs reflexively reach for the English pattern. The skill makes Claude pause, summarize the story, and rebuild — not just translate.

## Contributing

Issues and pull requests welcome. Particularly useful: new AI-tells you've spotted in the wild, missing anglicisms, or dialect/register notes (formal vs. casual, business vs. consumer).

## License

Apache-2.0 — see [LICENSE](LICENSE). Permissive open source: anyone can use, modify, and redistribute, including in commercial work, with attribution and the standard patent grant. Contributions are licensed under the same terms.
