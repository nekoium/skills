# Skills

Independent skills for AI agents. Install one folder or give your agent its `SKILL.md` directly.

## [Blue Grain](blue-grain-poster/)

Turn an event announcement into a poster without a fixed template.

```bash
npx skills add nekoium/skills --skill blue-grain-poster
```

### Lights Out, Listen to the Sea

*Twenty minutes of waves in a dark theater. Can you hear how far away the shore is?*

Two models, one event brief. Each pair shows independent first drafts: the brief alone on the left, the same brief plus Blue Grain’s design notes on the right.

**Grok 4.7** · A single word, *listen*, sits alone in the dark.

![Grok before and after: a wave crosses a dark page; the Blue Grain version separates the event details from the word “listen” in a dark panel.](blue-grain-poster/examples/grok-B.jpg)

**Gemini 4 Hydrogen High** · Follow the light cord down to the first ripples.

![Gemini before and after: a sound chart and timeline give way to a light cord and waves emerging from darkness.](blue-grain-poster/examples/gemini-B.jpg)

[Try the skill](blue-grain-poster/SKILL.md) · [See all four comparisons](blue-grain-poster/) · [How to evaluate it](blue-grain-poster/EVAL.md)

## [ConcerTA](concerta/)

The cure for chronic shift-left-maxxing. Remember what you were doing.

`npx skills add nekoium/skills --skill concerta`

[![Before: a check for reviewer consistency. After: Night Ferry · pick a poster sketch → Quick blind review → Reviewer consistency ← here, followed by the answer.](concerta/examples/night-ferry.png)](concerta/examples/night-ferry.png?raw=true)

*Typeset excerpts from two Pi conversations with the same prompts.*

[Read the package insert](concerta/) · [Try the skill](concerta/SKILL.md)

## [Adaptive Tutoring](adaptive-tutoring/)

Diagnose familiarity by concept groups first, map one concrete scenario, and teach one causal link at a time.

```bash
npx skills add nekoium/skills --skill adaptive-tutoring
```

Pairs directly with the 285 open concept maps at [Aria's University](https://nekoium.com/docs/university/).

[Read the guide](adaptive-tutoring/) · [Try the skill](adaptive-tutoring/SKILL.md)

[MIT](LICENSE)
