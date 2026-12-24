# Accessibility and user experience

## Accessibility

The baseline is WCAG 2.2 AA unless the repository states another level. Name the criterion in the finding.

- **Semantics:** a real `button`, `a`, `label` or heading rather than a clickable `div`. ARIA only where
  HTML has no equivalent, and with every state it promises (`aria-expanded` that really changes).
- **Keyboard:** everything reachable and operable, in a sensible order, with no trap. A dialog takes
  focus, closes on Escape and gives focus back.
- **Focus visible:** `outline: none` needs a replacement. Sticky headers must not cover the focused item.
- **Names:** icon buttons, inputs and images have an accessible name; decorative images have `alt=""`.
- **Announcements:** errors, loading and results that appear without a page load reach a screen reader.
- **Perception:** text contrast 4.5:1 (large text and controls 3:1), meaning not carried by colour alone,
  usable at 400% zoom, targets at least 24×24 px, `prefers-reduced-motion` respected.

Check what the shared component already provides before reporting its absence. Contrast, zoom and
screen-reader output cannot be proven from code alone: calculate it, run it, or list it under Needs
verification.

## User experience

- **States:** loading, empty, error, partial and slow. Which ones does the change forget?
- **Errors:** does the message say what happened and what to do next? Does the user keep their input?
- **Actions:** can a double click submit twice? Can a destructive action be undone or confirmed?
- **Consistency:** the same words, patterns and design-system components as nearby screens.
- **Text:** localised like the rest, survives long translations, no internal codes or stack traces.
- **Layout:** small screens, long content, layout shift while loading.

Taste is not a finding. Name the user and the step where they get stuck.
