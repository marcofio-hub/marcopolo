---
name: frontend-design
description: >-
  Guides the creation of distinctive, production-grade web interfaces with
  intentional aesthetic direction, strong typography, cohesive color systems,
  and purposeful motion. Use when building new landing pages, dashboards, UI
  components, or web apps from scratch, or when the user asks to apply the
  "Frontend Design" skill.
---

# Frontend Design

Create memorable, production-grade frontend interfaces that avoid generic,
cookie-cutter AI defaults. Commit to a clear aesthetic point of view before
writing code, and execute every detail with craft.

## Workflow

1. **Choose a clear design direction first**
   Before writing HTML, CSS, or components, decide:
   - **Purpose & audience**: Who uses this interface and what single feeling or
     job should it nail?
   - **Aesthetic direction**: Pick a bold, cohesive direction that fits the
     product (e.g., editorial/magazine, warm organic, brutally minimal,
     high-craft luxury, tactile paper/map, retro-futuristic, geometric/deco).
   - **Existing system check**: If the repo already has design tokens, a
     component library, or a style guide, respect and extend them unless the
     user explicitly asks for a redesign.

2. **Avoid generic defaults**
   Do not fall back on:
   - Default system/overused sans-serif stacks (`Inter`, `Roboto`, `Arial`) as
     both display and body fonts without deliberate pairing.
   - Cliché purple-to-blue linear gradients on plain white backgrounds.
   - Uniform, symmetrical three-column card grids for every section.
   - Flat, unlayered surfaces with arbitrary drop shadows and cramped spacing.

3. **Execute the core pillars**
   - **Typography**: Pair an expressive display face with a readable body face.
     Establish clear scale contrast, tight display tracking, comfortable body
     line-height, and restrained measure.
   - **Color & depth**: Define a restrained, cohesive palette with CSS custom
     properties (dominant surface, ink/neutral ramp, 1–2 intentional accents).
     Build atmosphere with subtle texture, borders, tint shifts, or layered
     surfaces instead of loud gradients.
   - **Layout & space**: Use generous whitespace, varied section rhythm, clear
     visual hierarchy, and occasional asymmetric or grid-breaking composition.
     Keep responsive behavior intentional across mobile and desktop.
   - **Motion & interaction**: Orchestrate a few meaningful transitions—initial
     hero reveal, crisp hover/focus states, or scroll-linked moments—rather
     than scattered decorative animations. Respect `prefers-reduced-motion`.

4. **Verify craft before finishing**
   - Check contrast, focus states, keyboard accessibility, and responsive
     wrapping at narrow and wide viewports.
   - Confirm no placeholder copy, broken assets, or inconsistent spacing tokens
     remain.
   - Run the project's build/lint checks or inspect the rendered output when
     possible.
