# ConcerTA

**The cure for chronic shift-left-maxxing.**

Remember what you were doing.

## Indications

You asked your AI to fix a button. Three hours later, you are designing a new programming language.

```text
L0 Fix the Save button · one click posts twice
└─ L1 Improve the form design
   └─ L2 Find a repeatable method for designing forms
      └─ L3 Validate the method on a few forms
         └─ L4 Design a better evaluation · screenshots miss double posts
            └─ L5 Validate the better evaluation · can it catch a known bug?
               └─ L6 Describe broken forms in a tiny test language
                  └─ L7 Should the language have a type system? ← here
```

Every step was reasonable. The button is still broken.

## Directions

```bash
npx skills add nekoium/skills --skill concerta
```

Keep working. At the first detour, your agent puts a small tree above its answer. You can also say “ConcerTA” to start. Read the top line for what you still owe yourself, and the arrow for where you are. Say “back to that” to bring a finding up one level, or “hide the path” to put the tree away.

## How to tell it’s working

Here’s the return trip, condensed. Each step spends the previous answer on the question above it.

| Back to | What comes back |
| --- | --- |
| L6 | Skip the type system. Our entire language fits on a napkin: `click Save → expect 1 POST`. |
| L5 | Try that check on the broken form. It counts **two**. Good: the check fails when it should. |
| L4 | Count requests after a click and after pressing Enter. Keep the screenshot for layout. |
| L3 | Try the design method on a form with both click and submit handlers. It looks fine and fails both checks. |
| L2 | Amend the method: trace each action to its handler. Give submission one owner. |
| L1 | Let the form own saving. The button’s only job is to submit. |

```text
L0 Fix the Save button · one click posts twice ← here
```

```diff
 <form onsubmit="save(); return false">
-  <button onclick="save()">Save</button>
+  <button type="submit">Save</button>
 </form>
```

One click, one save. Enter, one save. The tree disappears on the next reply.

## Package contents

One [plain-text skill](SKILL.md). No background process. No separate task tracker. [See an actual trial](EVAL.md).

*Software parody only. Not medical advice. No affiliation with any medication brand or manufacturer.*
