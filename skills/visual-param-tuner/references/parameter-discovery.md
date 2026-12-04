# Parameter Discovery

Use this reference when the user supplies a screenshot or locator without a concrete list of adjustable values.

## Inputs to Reconcile

- Screenshot: identify the page region, visual hierarchy, target component, current responsive frame, and visible state.
- Locator: accept a route, component name, CSS selector, `data-testid`, accessibility label, or source path.
- Source: inspect the owning component and styles before proposing a control.
- Runtime: use computed styles or a live DOM snapshot when available.

Read all available inputs together. A selector alone identifies an element, but not necessarily which visual properties the user wants to explore.

## Inventory Method

Start from the properties that visibly define the selected element:

1. Box and layout: width, min/max width, height, padding, margin, gap, grid columns, flex alignment, order.
2. Typography: font size, weight, line height, tracking, alignment, maximum text width, truncation, casing.
3. Surface: background, text color, border color/width/style, opacity, overlay, gradient stops.
4. Shape and depth: radius, shadow, blur, border, ring.
5. Transform and composition: translate, scale, rotation, clipping, object fit, aspect ratio.
6. Motion: duration, delay, easing, travel distance, stagger.
7. State and responsive behavior: hover, focus, active, visibility, stacking, breakpoint-specific values.

Keep only properties that can materially change the supplied screenshot and can be mapped back to code. Do not expose business data, content, permissions, or application logic as visual parameters.

## Control Selection

| Parameter kind | Default control |
|---|---|
| Continuous numeric value with useful bounds | Slider plus exact value readout |
| Precise integer or unit value where boundaries matter | Slider or step input, with bounded numeric entry |
| Small enumerated set | Segmented control or select |
| Larger enumerated set | Select |
| Binary behavior | Toggle or checkbox |
| Color | Native color input plus hex readout and swatch |
| Timing function | Select with named and custom cubic-bezier options |
| Free-form but constrained CSS value | Bounded text input with validation |

Do not use a textarea for a single numeric visual parameter. Do not use a slider when the available values are categorical.

## Range Derivation

Use the rendered value as the default and center the useful exploration space around it:

- Spacing and radius: include the current value and a moderate range that does not destroy usability.
- Font size and line height: preserve legibility; avoid offering values that make the target unreadable.
- Opacity: use practical bounds when fully transparent makes the target unrecoverable.
- Shadow and blur: keep values visibly selectable rather than spanning arbitrary extremes.
- Motion: respect reduced-motion behavior and avoid excessive durations.

When the exact range depends on viewport or token constraints, state the assumption in the option table.

## Selection Prompt

Present a compact table. Prefer `4-9` primary parameters, then optional secondary parameters.

```text
I found these tunable parameters for [target]:

Recommended
| # | Parameter | Control | Range / options | Current |
|---|---|---|---|---|
| 1 | Card width | Slider | 320-520 px | 420 px |
| 2 | Padding | Slider | 16-48 px | 24 px |
| 3 | Surface | Color | swatch + hex | #FFFFFF |

Optional
| # | Parameter | Control | Range / options | Current |
|---|---|---|---|---|
| 4 | Shadow blur | Slider | 0-64 px | 24 px |
| 5 | Title weight | Select | 500 / 600 / 700 | 600 |

Which should I expose? Reply with numbers, or say "recommended set".
```

Do not write frontend code until the user answers, unless the initial request already specified the controls and their behavior.
