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

![Excerpts from a Pi conversation with ConcerTA. The “← here” marker moves from testing for duplicates to comparing fixes, then back to Save. The agent removes onclick and delivers a submit button.](examples/save.png)

## Directions

```bash
npx skills add nekoium/skills --skill concerta
```

The path appears at the first detour. Say “ConcerTA” to start it yourself. Say “back to that” to return one level or “hide the path” to stop.

*Software parody only. Not medical advice. No affiliation with any medication brand or manufacturer.*
