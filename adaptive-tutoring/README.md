# Adaptive Tutoring

Turn any AI into a Socratic tutor that checks what you already recognize first, maps one concrete scenario, and walks through one causal step at a time—instead of dumping a 10-part syllabus or asking "Does that make sense?" every turn.

```bash
npx skills add nekoium/skills --skill adaptive-tutoring
```

## How it works

1. **Low-friction concept-group check** — Instead of quizzing definitions or generating a giant curriculum, it groups related terms into a few numbered clusters and asks which numbers look familiar by impression.
2. **Consequence-driven local map** — It anchors unfamiliar terms onto one real scenario and traces how one object, decision, or state changes before moving on.
3. **One causal link, then stop** — Every turn ends right where a discriminating question separates genuine understanding from surface fluency.
4. **Signal-driven adaptation** — Adapts to nine distinct learner signals (right answer/unclear why, formulas without purpose, forgotten terms, conflicting observations, etc.), and answers direct specific questions immediately without forcing the diagnostic flow.

## Try it

After installing, start a session with any topic or paste in a knowledge map:

> Use adaptive-tutoring to help me understand why a profitable order can still leave a store with zero cash to restock.

Or browse 285 ready-made concept maps across 28 core domains, 249 topics, and 8 exploratory fields at [Aria's University](https://nekoium.com/docs/university/), copy any map, and paste it straight into your agent.

You can also pass [SKILL.md](SKILL.md) directly into any system prompt or project instructions (Claude Projects, ChatGPT, etc.).

[MIT](../LICENSE)
