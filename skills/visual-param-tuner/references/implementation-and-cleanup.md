# Implementation and Cleanup

Use this reference after parameter selection or when the user already supplied a complete tuning request.

## Integration Choice

Choose in this order:

1. A temporary source component scoped to the page being tuned.
2. A runtime-injected overlay for local exploration when source integration would be disruptive.
3. A standalone preview only when no app target exists and the user accepts a sandbox.

Never modify production data or add a permanent route for the tuner.

## Application Patterns

### React or Similar

- Keep tuner state local to the temporary component.
- Apply values through a scoped wrapper using CSS custom properties or the component's existing style props.
- Reuse existing primitives, icons, and styling conventions.
- Do not lift tuning state into global application state unless the target already requires it.
- Cleanup must remove the component, hook, context, styles, imports, and any temporary test id.

### Vue, Svelte, or Similar

- Keep a reactive parameter object near the temporary tuner.
- Bind it to a scoped style object or CSS custom properties on the target wrapper.
- Avoid permanent global stores and routes.
- Cleanup must remove the reactive state, component, style block, imports, and mount point.

### Vanilla or Runtime Overlay

- Confine the overlay to one mount function with an explicit teardown function.
- Use a single style scope, preferably custom properties on the target, rather than rewriting several global rules.
- Remove document and window listeners in teardown.
- Mark the overlay with `data-visual-param-tuner`.
- Never inject arbitrary HTML, execute user-entered JavaScript, or use `eval`.

## Panel Behavior

- Dock the panel so the tuned element remains visible.
- Use a fixed safe-area-aware position and keep a high but isolated stacking layer.
- On narrow screens, use a sheet or collapsible panel that does not cover the target permanently.
- Show each parameter's exact value beside its control.
- Include reset and a single copy action.
- Use an icon with a tooltip for collapse/reset when the app has an icon system.
- Keep labels short and technical where precision matters, such as `padding` or `title.weight`.
- Do not add instructional prose, feature descriptions, or decorative cards inside the app.

## Live Preview

Prefer scoped CSS variables:

```css
[data-tuning-target] {
  --tune-card-width: 420px;
  --tune-card-padding: 24px;
}
```

Apply the variables to the actual target properties:

```css
width: var(--tune-card-width);
padding: var(--tune-card-padding);
```

For a parameter that cannot travel through CSS, use the component's native style or prop mechanism. Do not mutate unrelated selectors.

If controls affect different breakpoints, maintain a parameter object per breakpoint and preview the currently selected breakpoint. Do not overwrite one breakpoint with another.

## Copy Behavior

On click, serialize the current state and call `navigator.clipboard.writeText`. Provide a textarea or selection-based fallback for browsers that deny clipboard access. Show compact success feedback on the button, not an alert.

The copied text must contain:

- `target_route`
- `source`
- `selector`
- `breakpoint`
- `viewport`
- one `parameters` list with stable `id`, readable `label`, exact `value`, and `css_property`

Do not copy the temporary CSS variable names as the public parameter contract. Copy the final CSS property and exact value that should survive cleanup.

## Final Source Application

Map each copied `id` to the source property. Preserve the user's selected value:

- If a project token resolves to that exact value, use the token.
- If the closest token changes the value, use the literal value and mention the deviation.
- If the project uses utility classes, apply the closest exact utility or a scoped arbitrary value only when supported by the system.
- If the selected value is invalid for the target, stop and report the incompatibility rather than silently clamping it.

Apply values only to the target and breakpoint represented by the brief. If the brief should affect a shared component, state the wider impact before changing every instance.

## Cleanup Checklist

Before finalizing:

1. Remove tuner mount points, components, style blocks, and routes.
2. Remove tuner-only state, context providers, event listeners, helpers, and imports.
3. Remove temporary CSS variables, classes, inline styles, z-index changes, and overlays.
4. Remove added dependencies, scripts, and lockfile entries used only for tuning.
5. Search the repository for `visual-param-tuner`, `data-visual-param-tuner`, copied parameter ids, and temporary component names.
6. Run relevant formatting, type checking, tests, and build checks.
7. Verify the target at the copied breakpoint and at least one adjacent breakpoint when responsive behavior changed.

## Failure Handling

- If the tuner cannot update the intended element live, stop and fix targeting before presenting copy controls.
- If the user copies values but the target is no longer identifiable, ask for the source or selector that changed.
- If removing the tuner would also remove necessary page structure, move the final values into the real component before deleting the wrapper.
- If verification cannot run, state which checks were unavailable and what visual behavior remains unverified.
