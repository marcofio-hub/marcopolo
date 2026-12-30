---
name: debug
description: >-
  Enforces systematic, evidence-based root-cause debugging before writing fixes.
  Use when tests fail, builds break, runtime errors occur, behavior diverges
  from expectations, or when the user asks to use the "Debug" skill.
---

# Debug

**Iron rule: no fixes without root-cause investigation first.** Do not guess and
patch symptoms—prove why the failure happens, then make the smallest fix that
eliminates the cause.

## Workflow

1. **Reproduce reliably**
   - Capture the exact command, input, stack trace, or steps that trigger the
     failure.
   - If you cannot reproduce it yet, gather more evidence (logs, environment
     diff, state) instead of guessing at code changes.

2. **Isolate & trace backward**
   - Read the full error message and stack trace carefully—never skim past the
     first real error.
   - Trace the bad value or unexpected state backward from the crash/assertion
     to the point where it first went wrong.
   - Narrow the scope by checking recent changes (`git diff`), comparing working
     vs. broken cases, or creating a minimal repro.

3. **Form and test a hypothesis**
   - State a concrete hypothesis: *"X fails because Y receives Z when W happens."*
   - Test one variable at a time with targeted inspection, a focused test, or
     temporary diagnostic logging.
   - If the evidence disproves your hypothesis, revise it rather than piling on
     workarounds.

4. **Fix the root cause minimally**
   - Make the smallest clean change that fixes the underlying cause.
   - Avoid unrelated refactors or sweeping edits in the same step.
   - Remove any temporary debug logging after confirming the fix.

5. **Verify & guard against regressions**
   - Re-run the original reproduction step and confirm it passes.
   - Run the relevant test suite or build checks.
   - Add a focused regression test if the bug was non-trivial and testable.

## Anti-Patterns to Avoid

- **Null-check band-aids** that silence a crash without explaining why the value
  was missing.
- **Timeout bumps or blind retries** to hide race conditions or slow paths.
- **Weakening or deleting failing assertions** instead of fixing the behavior.
- **Shotgun edits** changing multiple unrelated things at once.
