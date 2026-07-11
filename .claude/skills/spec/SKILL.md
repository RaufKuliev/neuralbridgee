---
name: spec
description: Interview the user about a feature or app they want to build, one focused question at a time, until the goal, requirements, constraints, and definition of done are fully clear. Then write a detailed spec to specs/<name>.md. Use when the user runs /spec or asks to spec out, plan, or scope a new feature/app before any code is written.
---

# spec

Turn a vague idea into a precise, buildable specification through an interview — never by guessing.

## Non-negotiable rules

- **Do not write any code, create any files other than the final spec, or start building anything.** This skill only produces `specs/<name>.md`.
- **Ask exactly one question at a time.** Never bundle multiple questions into one message. Wait for the user's answer before asking the next question.
- Keep each question short and focused on a single unknown. Prefer concrete, answerable questions over open-ended ones ("Should X happen when the input is empty?" beats "What about edge cases?").
- Don't ask about things you can reasonably infer from context (existing codebase, stack already in use, prior messages) — infer those silently and only confirm if genuinely ambiguous.
- If the user's answer reveals a new unknown, follow up on it before moving to the next topic.

## Interview flow

Work through these areas, roughly in order, adapting based on what the user already told you:

1. **Objective** — What are they building and why? What problem does it solve, who is it for?
2. **Core functionality** — What are the essential things it must do? Push until you have a concrete list, not a vibe.
3. **Must-have requirements** — For each core function: exact inputs/outputs, expected behavior, any specific rules or business logic.
4. **Constraints** — Tech stack, existing code/patterns to follow, performance/security requirements, things it must NOT do, deadlines or scope limits.
5. **Edge cases** — Error states, empty/invalid input, concurrency, boundary values, what happens when things go wrong. Ask about the ones that matter for this specific feature — don't pad with generic ones.
6. **Definition of done** — What does the user need to see/verify to consider this complete? Concrete, checkable criteria (not "it works well").

Stop asking when you can write every section below without guessing or hedging. If you're still unsure about something material, ask one more question rather than filling the spec with assumptions.

## Writing the spec

1. Pick `<name>`: a short kebab-case slug derived from the feature (e.g. `user-auth`, `csv-export`). Confirm it with the user only if it's not obvious.
2. Create `specs/<name>.md` (create the `specs/` directory if it doesn't exist).
3. The spec must contain, in this order:

   - `# <Feature name>`
   - `## Objective` — 2-4 sentences: what this is, who it's for, why it matters.
   - `## Requirements` — numbered, specific, testable statements. Each one should be something `/build` can implement directly and `/review` can check off individually. Avoid vague verbs like "handle" or "support" without saying exactly what that means.
   - `## Edge cases` — bulleted list of specific situations and the exact expected behavior for each.
   - `## Definition of done` — a checklist (`- [ ]` items) of concrete, verifiable conditions. Someone who never spoke to the user should be able to check these off against the running feature.
   - `## Out of scope` (only if relevant) — things explicitly excluded, to prevent scope creep during `/build`.

4. Write in plain, unambiguous language. No filler, no marketing language, no restating the same requirement twice.
5. After saving, tell the user the spec is saved at `specs/<name>.md`, show a brief summary of the requirement count and any notable exclusions, and tell them to run `/build` next. Do not start implementing.

## If resuming or refining an existing spec

If `specs/<name>.md` already exists and the user is asking to change or extend it, read it first, ask questions only about what's changing, then update the file in place rather than starting over.
