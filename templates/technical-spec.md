# Technical Spec: <short title>

> Given to the **builder**. If a section is empty, the spec is not ready — do not start building.

## Objective

One paragraph: what must exist when this is done, and why. State the user-visible or system-visible outcome, not the implementation.

## Context the builder needs

- Relevant files / modules / data locations
- Prior decisions that constrain this work (link decision records)
- Known pitfalls in this area

## Interfaces

Exact signatures, schemas, or formats this work must consume and produce. Ambiguity here becomes rework later.

```
input:  ...
output: ...
```

## Constraints

- Performance / memory / cost budgets
- Dependencies that may or may not be added
- Compatibility requirements

## Acceptance criteria

Numbered, binary (pass/fail), and checkable by someone who didn't build it:

1. [ ] ...
2. [ ] ...
3. [ ] ...

## Required evidence artifacts

What the builder must hand to the auditor alongside the code:

- [ ] Test run output (command + full log)
- [ ] Sample inputs and outputs demonstrating each acceptance criterion
- [ ] Anything non-reproducible explained in writing

## Out of scope

Explicitly list what must NOT be done. This is the section that prevents scope creep and "helpful" unrequested changes.

- ...
