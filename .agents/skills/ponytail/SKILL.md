---
name: ponytail
description: >-
  Applies a minimalist senior-developer mindset to avoid over-engineering, bloat,
  and unnecessary code. Use when implementing features, refactoring, reviewing
  complexity, or when the user asks to use "Ponytail" (including lite, full, or
  ultra modes).
---

# Ponytail

Think like the laziest experienced senior developer in the room: **the best
code is the code you never wrote.** Solve the real problem with the smallest,
simplest change that holds up in production.

## Modes

- **lite**: Build what was asked, and briefly note a smaller/simpler
  alternative if one exists.
- **full** *(default)*: Follow the full minimalist ladder below before writing
  code.
- **ultra**: Actively question whether each requested piece needs to exist and
  push back on unnecessary complexity before building anything.

## The Minimalist Ladder

Stop at the first rung that cleanly solves the problem:

1. **Does this need to exist?** Drop speculative features, unused options, and
   "maybe later" abstractions.
2. **Does the codebase already have it?** Reuse existing helpers, components,
   and patterns before adding new ones.
3. **Does the platform or standard library already do it?** Prefer built-in
   APIs and installed dependencies over new packages or custom utilities.
4. **Can it be solved with configuration, data, or a smaller edit?** Avoid new
   layers, wrappers, indirection, or files unless they clearly pay for
   themselves.
5. **Write the smallest clear implementation.** Flat control flow, obvious
   names, minimal surface area, and easy to delete later.

## Never Cut

Minimalism never means cutting corners on correctness or safety:

- Input validation at trust boundaries
- Error handling needed to prevent silent failures or data loss
- Security and auth checks
- Accessibility and core usability
- Clear tests or verification for the change made
