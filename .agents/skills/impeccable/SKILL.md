---
name: impeccable
description: >-
  Applies design-director standards to plan, audit, critique, and polish web UI
  with clear surface modes, strict anti-pattern checks, and reusable design
  systems. Use when the user asks to use "Impeccable", critique or audit a UI,
  polish visual craft, adjust boldness/restraint, refine typography or color,
  or extract ad-hoc styles into tokens and components.
---

# Impeccable

Elevate frontend work from "functional default" to high-craft design quality by
matching ambition to surface purpose, eliminating common visual anti-patterns,
and refining interfaces through focused design passes.

## Surface Modes

Identify the surface mode first—it governs how bold or restrained to be:

- **Persuade & Experience** (marketing pages, hero moments, showcases,
  onboarding stories): Commit to a strong, memorable point of view with
  expressive typography, atmosphere, and visual storytelling.
- **Operate & Read** (dashboards, planners, forms, settings, dense content):
  Prioritize precision, predictability, scannability, visual quiet, and low
  cognitive load.

## Project Context

When working on an ongoing product, check for (or offer to create) lightweight
context files so design decisions stay consistent across sessions:

- `PRODUCT.md`: Target user, core jobs-to-be-done, surface type, and tone.
- `DESIGN.md`: Color tokens, typography scale, spacing rhythm, elevation,
  component conventions, and explicit visual "do / don't" rules.

## Focused Design Passes

Apply only the pass the user needs (or combine them in order when doing a full
review):

- **init**: Gather surface mode, audience, brand tone, and constraints, then
  draft `PRODUCT.md` and `DESIGN.md`.
- **audit**: Check accessibility (contrast, focus, landmarks, labels),
  responsive breakpoints, spacing consistency, states (empty/loading/error),
  and token drift. Report prioritized issues with concrete fixes.
- **critique**: Review visual hierarchy, alignment, density, focal point, copy
  clarity, and whether the UI feels intentional or generic. Be specific and
  direct about what weakens the design.
- **polish**: Fix micro-alignment, optical spacing, border/shadow consistency,
  hover/active/focus transitions, and rough edges without changing the concept.
- **bolder**: Increase visual conviction—stronger typographic contrast, richer
  surface depth, clearer focal anchor, and more decisive color use.
- **quieter**: Reduce visual noise—soften borders, cut redundant cards/badges,
  widen whitespace, and calm competing accents.
- **typeset**: Tighten font pairing, type scale, line height, letter spacing,
  tabular numerals, and reading measure.
- **colorize**: Replace flat or cliché colors with a cohesive token palette,
  proper surface/ink contrast steps, and purposeful accent restraint.
- **animate**: Add purposeful state transitions and micro-interactions with
  consistent easing/duration tokens and `prefers-reduced-motion` support.
- **extract**: Consolidate repeated ad-hoc styles into reusable CSS variables,
  tokens, and components.

## Anti-Patterns to Catch

- Generic card-soup layouts where every piece of text sits in a bordered box.
- Weak hierarchy where headings, labels, and body text barely differ.
- Competing CTAs or accents screaming for attention on the same view.
- Missing empty, loading, error, or disabled states.
- Inconsistent radii, spacing increments, or icon stroke weights.
- Decorative effects that hurt legibility, contrast, or task speed.
