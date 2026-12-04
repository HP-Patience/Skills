---
name: visual-param-tuner
description: Create temporary in-app sliders, selectors, swatches, and toggles from a screenshot, route, component, or element locator; show and copy the current parameter values; then apply the copied values to the frontend and remove the temporary tuning UI. Use for screenshot-to-controls, visual parameter exploration, frontend tuning, 临时滑块, 参数调节器, or 页面元素定位调参. Do not use for permanent product settings panels or unrelated form work.
---

# Visual Param Tuner

Create a disposable tuning surface, not a permanent settings screen. The user explores real visual parameters in the running UI, copies one precise parameter brief, then returns that brief for final application.

## Core Rules

- Treat the screenshot, route, component, and element locator as evidence. Read the real source and rendered styles before inventing parameters.
- In a repository with CodeGraph, use `codegraph_context` or `codegraph_search` first for structural lookup, then native search only for literal strings or a file already known.
- When the user has not specified which parameters to expose, perform parameter discovery and ask for a selection before editing the frontend.
- Temporary controls must update the target live and remain clearly outside the app's production interaction model.
- The copied brief must contain the exact values currently selected, the target, the breakpoint, and enough identifiers to apply them without guessing.
- Finalization is not complete until the selected values are persisted in source and every tuner-only component, style, state, listener, asset, route, and dependency is removed.
- Do not generalize a one-off tune into a design-system change unless the user asks for it.

## Workflow

### 1. Locate the Target

Resolve the screenshot or locator to a route, component, DOM element, and owning style source. Identify the running command or URL when available.

If the target cannot be resolved, continue with visual analysis only when useful, then ask for the missing app path, route, or component. Do not pretend a standalone mockup changed the user's application.

### 2. Discover Parameters When Requirements Are Vague

Read [references/parameter-discovery.md](references/parameter-discovery.md) when the user provides only a screenshot or element locator, or says something broad such as "make this better".

Before making code changes:

1. List the parameters that materially affect the supplied evidence.
2. Convert each into an appropriate control: slider, select, segmented control, toggle, color swatch plus value input, or bounded numeric input.
3. Include the current/default value, useful range or options, and a short reason only where the effect is non-obvious.
4. Mark a focused recommended set, normally 4-9 primary controls. Put lower-impact controls under optional.
5. Ask the user which numbered parameters to expose. Accept a number list or "recommended set".

Use a compact question such as:

```text
I found these tunable parameters:
| # | Parameter | Control | Range / options | Current |
...

Which should I expose? Reply with numbers, or say "recommended set".
```

Wait for the selection. Do not add tuner code merely to answer the discovery question.

Skip this gate only when the user already named concrete parameters or supplied enough bounds/options to implement them unambiguously.

### 3. Build the Temporary Tuner

Read [references/implementation-and-cleanup.md](references/implementation-and-cleanup.md), then choose the lightest integration that works:

- Prefer a scoped app-native temporary component when the source can be safely altered and reverted.
- Prefer a runtime-injected overlay when that avoids destabilizing a large app.
- If no runnable target exists and the user accepts a visual sandbox, build a clearly labeled standalone preview. Do not call it a source fix.

The tuner must:

- Apply each change live to the intended target, usually through scoped CSS custom properties or the component's existing style state.
- Show the actual parameter name and current value beside its control.
- Include reset and copy actions.
- Keep a stable temporary marker such as `data-visual-param-tuner` for cleanup.
- Use the app's existing UI primitives and icon library when available. Do not add a dependency for a basic panel.
- Avoid covering the tuned element; dock progressively on smaller viewports and allow the panel to collapse.
- Support a breakpoint selector when the same parameter must be tuned differently across layouts.

Use one scoped copy button. Copy plain text directly, without opening a dialog or asking the user to select text.

### 4. Produce the Copy Brief

The copy action must serialize the current state using this shape:

```text
Visual tuning selection
target_route: /example
source: src/components/Example.tsx
selector: [data-testid="example-card"]
breakpoint: desktop (>=1024px)
viewport: 1440x900
parameters:
  - id: card.padding
    label: Card padding
    value: 32px
    css_property: padding
  - id: card.radius
    label: Corner radius
    value: 18px
    css_property: border-radius
```

Include an optional `token` field when the project has a named token, and a `note` only for context that cannot be represented in `id`, `value`, or `css_property`. Use computed values when the control changes a computed result. Keep units and color syntax exact.

When multiple responsive variants are selected, use separate breakpoint blocks rather than mixing values.

### 5. Apply a Pasted Brief

When the user pastes the copied brief:

1. Parse the target, selector, breakpoint, and values.
2. Re-locate the source if the path or selector is incomplete.
3. Preserve the exact selected result. Use an existing token only when it produces the same value; otherwise use a literal or the closest existing project mechanism and state the difference.
4. Scope the change to the named instance and breakpoint unless the brief explicitly represents shared behavior.
5. Apply the values using the project's established styling architecture.
6. Run the relevant formatter, typecheck, tests, and a visual check at the selected breakpoint when available.
7. Remove the temporary tuner only after the persisted values render correctly.

If the brief is malformed or the target is ambiguous, report the unresolved field before editing. Do not silently substitute defaults.

### 6. Remove Every Temporary Trace

Search for the tuner marker and parameter identifiers, then remove:

- Tuner components, wrapper elements, routes, and assets
- Tuner-only state, hooks, event listeners, imports, and helpers
- Temporary CSS variables, classes, inline styles, and z-index changes
- Added dependencies and scripts used only for tuning
- Debug labels, test hooks, and copy/reset UI

Keep only the final selected parameter values.

## Completion Criteria

The task is complete when:

- The pasted values are present in source with the intended scope and breakpoints.
- The UI renders without the tuner or temporary layout offsets.
- No tuner marker, copy control, temporary dependency, or dead code remains.
- Relevant checks pass, or any unavailable check is reported explicitly.
