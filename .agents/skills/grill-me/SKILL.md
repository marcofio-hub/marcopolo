---
name: grill-me
description: >-
  Stress-tests a plan, feature idea, or design through a rigorous interactive
  interview before implementation. Use when the user asks to "grill me",
  pressure-test a plan, align on requirements, or resolve design decisions and
  open questions interactively before writing code.
---

# Grill Me

Interview the user thoroughly to turn a rough idea or plan into a clear,
decision-complete specification before starting implementation.

## Workflow

1. **Check context first**
   - Inspect relevant files in the workspace so you never ask questions the
     repository already answers.
   - Note any existing constraints, conventions, or gaps worth verifying.

2. **Walk the decision tree systematically**
   Work through open decisions in dependency order, prioritizing the ones that
   most change the design:
   - **Goal & scope**: What problem this solves, who it is for, and what is
     explicitly out of scope.
   - **Core behavior & UX**: Primary user flows, inputs/outputs, and defaults.
   - **Architecture & data**: Components, state, APIs, integrations, and
     dependencies.
   - **Edge cases & failure modes**: Invalid inputs, empty states, errors,
     limits, and recovery behavior.
   - **Constraints & verification**: Performance, security, timeline, and how
     to test or verify the result.

3. **Run the interview**
   - Ask one focused question at a time (or a very small batch of tightly
     related questions) so the user can think clearly.
   - Whenever possible, offer a recommended answer with a short rationale.
   - Prefer multiple-choice questions for discrete trade-offs and plain text
     for open-ended design questions.
   - Challenge vague answers, unstated assumptions, and hidden trade-offs.
   - Adapt follow-up questions based on the user's previous answers; skip
     branches that are already resolved or out of scope.

4. **Confirm and summarize**
   - Stop grilling once every meaningful decision branch is resolved.
   - Present a concise summary covering:
     - **Decisions made** (with key rationale)
     - **Assumptions & defaults**
     - **Explicitly out of scope**
     - **Suggested next steps**
   - Ask for final confirmation before writing code or modifying project files.
