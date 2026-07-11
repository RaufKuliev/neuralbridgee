---
name: build
description: Read a spec from specs/<name>.md and implement exactly what it describes, without adding features, refactoring unrelated code, or inventing requirements. Reports which spec requirements were covered when done. Use when the user runs /build or asks to implement/build a feature that has a spec file.
---

# build

Implement precisely what a spec says — nothing more, nothing less.

## Finding the spec

- If the user names a spec (e.g. `/build user-auth`), read `specs/user-auth.md`.
- If no name is given: look in `specs/`. If there's exactly one spec file, use it. If there are multiple, ask the user which one. If `specs/` is empty or missing, tell the user to run `/spec` first — do not guess at requirements.
- Read the entire spec file before writing any code.

## Non-negotiable rules

- **Build exactly what the spec describes.** Do not add features, options, error handling, abstractions, or polish that the spec doesn't ask for, even if they seem like good practice.
- **Do not refactor unrelated code.** Touch only what's necessary to implement the spec's requirements. If you notice unrelated issues, note them at the end for the user instead of fixing them inline.
- **Do not invent requirements.** If the spec is ambiguous or silent on something you need to decide to proceed, make the smallest reasonable assumption consistent with the rest of the spec and state it explicitly in your final report — don't silently expand scope. If the ambiguity is significant enough that guessing wrong would mean rebuilding, ask the user instead of guessing.
- Follow the codebase's existing patterns, style, and conventions for anything the spec doesn't dictate (e.g. file layout, naming, libraries already in use).
- Respect the spec's "Out of scope" section — do not implement anything listed there.

## Workflow

1. Read `specs/<name>.md` in full.
2. Make a mental (or scratch) checklist of every numbered requirement, every edge case, and every definition-of-done item.
3. Implement the requirements. Prefer editing existing files over creating new ones, matching the surrounding code style.
4. Handle every edge case listed in the spec explicitly — don't skip any, don't add ones that aren't listed.
5. Run whatever build/lint/test commands are available for the project to confirm the code actually works, and fix failures before reporting completion.

## Reporting completion

When finished, give the user a report structured as:

- **Requirements covered** — list each requirement from the spec's `## Requirements` section and a one-line note on how it was implemented (with `file:line` references where useful). This list is what `/review` will check against the spec, so make it complete and specific — don't summarize multiple requirements into one line.
- **Edge cases handled** — same format, one line per edge case from the spec.
- **Assumptions made** — anything you had to decide because the spec didn't specify it.
- **Not done / blocked** — anything from the spec you could not complete, and why.

Do not claim a requirement is covered unless you actually implemented and, where feasible, verified it. After reporting, tell the user to run `/review` to verify the build against the spec.
