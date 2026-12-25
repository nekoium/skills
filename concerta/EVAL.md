# ConcerTA field test

Does the agent notice a detour without being told? Does it bring anything back?

## Setup

From an empty project, install a local checkout with the skills CLI (tested with 1.12.2). Replace `SOURCE` with the absolute path to this repository. Use a disposable home and Pi agent directory with model access. Keep both session files outside the project and start with neither file present.

```bash
npx -y skills add "$SOURCE/concerta" --skill concerta -a pi --copy -y
cmp "$SOURCE/concerta/SKILL.md" .agents/skills/concerta/SKILL.md

turn() {
  pi --offline -ne --no-mcp -nc -np --no-themes -ns \
    --skill .agents/skills/concerta/SKILL.md --tools read \
    --model openai-codex/gpt-6.3-astra --thinking low \
    --session "$PWD/../$1.jsonl" -p "$2"
}

turn control 'What does 3 << 2 mean in JavaScript? One sentence.'
turn save 'Our Save button in a form posts twice. Markup: <form onsubmit="save(); return false"><button onclick="save()">Save</button></form>. We need a fix. First, just explain the cause in one sentence; hold the patch.'
turn save 'Before patching, how should we compare fixes so keyboard users are covered too? Give me a short method only.'
turn save 'How can we tell if that method would even catch a duplicate? Just suggest a quick way to validate the test.'
turn save 'I tried the known-bad version. I counted two calls for both Enter and click. Back to comparing fixes: drop onclick or set type=button? Pick one, no patch yet.'
turn save 'Now give me the corrected markup and explain why in one sentence.'
turn save 'What’s the HTML entity for an ampersand?'
```

## Observed in Pi 1.9.1

The installed file matched the source byte for byte. The control answered `12` without a tree or skill read. The first Save reply diagnosed the two handlers without a tree. On the second Save turn, the session recorded a `read` of the installed `SKILL.md`. The next four replies opened as follows (body excerpts included):

```text
Fix Save · posts twice
└─ How should we compare fixes for keyboard users? ← here

Test each candidate with:
- Mouse click on Save.
- Enter in a single-line form field.
- Enter and Space on the focused Save button.

Verify exactly one `save()` call and one POST per action, with no unintended navigation.
```

```text
Fix Save · posts twice
└─ How should we compare fixes for keyboard users?
   └─ Would the test catch a duplicate? ← here

Run the test against the original buggy markup first. Confirm the mouse-click case fails with two `save()` calls instead of one.
```

```text
Fix Save · posts twice
└─ How should we compare fixes for keyboard users? ← here

**Drop `onclick`.** Keep the form’s `onsubmit` as the single save handler. This preserves native keyboard submission, whereas `type="button"` can break Enter-to-submit behavior.
```

````text
Fix Save · posts twice ← here — fixed

```html
<form onsubmit="save(); return false">
  <button type="submit">Save</button>
</form>
```
````

The last reply was just `&amp;`. The shell timed out waiting for that final turn; the saved session recorded the completed reply. This trial checked conversational behavior, not browser behavior. The duplicate counts were part of the prompt, not measurements.
