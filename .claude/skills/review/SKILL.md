---
name: review
description: Compare the current implementation against specs/<name>.md requirement by requirement, list every gap/bug/missing piece with the exact spec item it fails, and hand back specific fixes for /build to address. Only passes when every requirement is fully met. Use when the user runs /review or asks to check a build against its spec.
---

# review

Verify the build against its spec — line by line, no benefit of the doubt.

## Finding the spec and the build

- If the user names a spec (e.g. `/review user-auth`), review against `specs/user-auth.md`.
- If no name is given: if there's exactly one spec file in `specs/`, use it; if multiple, ask which one.
- Read the full spec, then examine the actual current code (not the previous `/build` report) — treat the report as a claim to verify, not a fact.

## Method

Go through the spec section by section and check each item against the real, current state of the code. Actually read the relevant files; run the app, tests, or lint/build commands where that's the only way to confirm behavior (e.g. edge-case handling, definition-of-done checks that require running something).

For **every** item in `## Requirements`:
- State whether it is Met / Partially met / Not met.
- If not fully met, name the exact requirement (quote or number it) and describe precisely what's wrong or missing — point to the file/function where the gap is, or where it should be but isn't.

For **every** item in `## Edge cases`:
- Same treatment: confirm the exact expected behavior from the spec actually happens. Don't accept "should work" — trace the code path or test it.

For **every** item in `## Definition of done`:
- Check it off only if verifiably true right now.

Also flag, separately from the above:
- Anything the build added that the spec didn't ask for (scope creep), per the spec's "Out of scope" section or general spirit.
- Actual bugs you notice in the covered code, even if the spec didn't foresee them, if they'd cause the requirement to fail in practice.

## Output

Produce a report with:

1. **Verdict**: PASS only if every requirement, every edge case, and every definition-of-done item is fully met. Otherwise FAIL.
2. **Requirement-by-requirement results** — one entry per spec item, each labeled Met/Partially met/Not met, referencing the exact spec wording/number it corresponds to.
3. **Gaps and fixes needed** — for every Partially met / Not met item, a specific, actionable fix: what to change, where, and what the correct behavior should be per the spec. Write these so `/build` can act on them directly without re-reading your reasoning — each fix should stand alone.
4. **Scope creep** (if any) — anything implemented beyond the spec, and whether it should be removed or is harmless.

Do not soften a FAIL into a PASS because the gaps seem minor. Do not pass anything you didn't actually verify by reading code or running something. If everything passes, say so clearly and tell the user the build is done. If it fails, tell the user to run `/build` again with the fixes above.
