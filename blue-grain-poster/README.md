# Blue Grain

Turn an event announcement into a poster with bold type, warm paper and a touch of Klein blue. No fixed layout or stock artwork.

```bash
npx skills add nekoium/skills --skill blue-grain-poster
```

**Repair Café · Grok 4.7** — Same brief, two independent first drafts. The left got the announcement and output requirements. The right also got a short set of [design notes](SKILL.md#visual-language).

![Before: Repair Café leads the page. After: a blue stroke splits the characters for “take apart.”](examples/grok-A.jpg)

The first poster tells you the event’s name. The second shows what you’ll do there: a blue stroke pulls apart the two characters that mean *take apart*. The trade-off is a much smaller event name.

## Try it

After installing, paste an announcement into your agent with this prompt:

> Use blue-grain-poster to turn the announcement below into a poster for our group chat. Give me a PNG and editable HTML. Keep the poster in the language of the announcement.

Or pass [SKILL.md](SKILL.md) directly to your agent. It needs an HTML renderer and fonts that cover the language you’re using. Remove private details before sharing your brief. Check dates, venue, registration and safety notes before posting.

## Same direction, different decisions

**Lights Out, Listen to the Sea · Grok 4.7**

![Before: a single wave crosses a dark page. After: a light column of details faces a dark field with the word “listen.”](examples/grok-B.jpg)

The right-hand poster leaves *listen* alone in the dark. It feels related to the repair poster. For the hush of a whole room going dark, you might prefer the original.

**Lights Out, Listen to the Sea · Gemini 4 Hydrogen High**

![Before: sound levels and a timeline. After: a light pull hangs above waves that slowly emerge from black.](examples/gemini-B.jpg)

Follow the light cord down. The further you look into the dark, the clearer the waves become.

**Repair Café · Gemini 4 Hydrogen High**

![Before: a repair diagram with boxed instructions. After: a disassembled clock on a blue work mat next to a cup of tea.](examples/gemini-A.jpg)

The scattered parts tell a story, but the clock, cup and headline still compete for attention. Even the word for Saturday breaks across two lines.

## What the comparison shows

Each pair uses the same model and fictional Chinese brief. Only the right-hand run got the visual guidance, in its original Chinese wording. Neither run saw a template, example image or the other draft. We removed organization labels and resized and compressed the images for display. Design and copy errors remain. These are examples, not a win rate or a test of the English translation.

[Briefs and evaluation method](EVAL.md) · [MIT](../LICENSE)
