# Accessibility and user experience

## Accessibility

The baseline is WCAG 2.2 AA unless the repository states another level. Name the criterion in the finding.

- **Semantics:** a real `button`, `a`, `label` or heading rather than a clickable `div`. ARIA only where
  HTML has no equivalent, and with every state it promises (`aria-expanded` that really changes).
- **Keyboard:** everything reachable and operable, in a sensible order, with no trap. A dialog takes
  focus, closes on Escape and gives focus back.
- **Focus visible:** `outline: none` needs a replacement. Sticky headers must not fully hide the focused
  item.
- **Names:** icon buttons, inputs and images have an accessible name; decorative images have `alt=""`.
  The accessible name contains the visible label (`aria-label="Close"` on a button that reads "Cancel"
  breaks voice control).
- **Announcements:** errors, loading and results that appear without a page load reach a screen reader.
- **Forms:** each error is text tied to its field (`aria-describedby`, `aria-invalid`), not only a red
  border. Login, password and code fields accept paste and autofill (`autocomplete` set, no paste block).
- **Pointer and hover:** dragging (sort, slider, map) also works by single clicks; a keyboard alternative
  alone does not meet 2.5.7. Content shown on hover also appears on focus, can itself be hovered and
  closes on Escape.
- **Perception:** text contrast 4.5:1 (large text, control boundaries and icons 3:1), meaning not carried
  by colour alone, no horizontal scrolling at 320 CSS px width (400% zoom), targets at least 24×24 CSS px
  unless inline in a sentence or spaced so a 24 px circle centred on each touches no other target or its circle. Motion
  that starts by itself and runs over 5 s can be paused. `prefers-reduced-motion` is AAA (2.3.3): outside
  the baseline unless the repository asks for it.

Check what the shared component already provides before reporting its absence. The absence of code (no
role, no key handler, no focus call) is evidence enough without a browser. Contrast, reflow and
screen-reader output cannot be proven from code alone: calculate it (contrast from the two colour values)
or run it. What stays unchecked goes under Coverage, or under Needs verification when it could stop a
user completing a task.

## User experience

- **States:** loading, empty, error, partial and slow. Which ones does the change forget?
- **Errors:** does the message say what happened and what to do next? Does the user keep their input?
- **Actions:** can a double click submit twice? Can a destructive action be undone or confirmed?
- **Consistency:** the same words, patterns and design-system components as nearby screens.
- **Text:** localised like the rest, survives long translations, no internal codes or stack traces.
- **Layout:** small screens, long content, layout shift while loading.

Taste is not a finding. Name the user and the step where they get stuck.
