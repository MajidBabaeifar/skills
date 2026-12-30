# Visuals

These work in descriptions on both GitHub and GitLab:

| To show | Use |
| --- | --- |
| Before and after, or measurements | A table |
| Where the behaviour now differs in a flow | A Mermaid `flowchart` |
| Who calls whom, and in what order | A Mermaid `sequenceDiagram` |
| States and how they change | A Mermaid `stateDiagram-v2` |
| Changed logic | A `diff` block |
| A user interface change | Screenshots, before and after, with alt text; a short recording for motion |
| Long detail | `<details>` with a `<summary>`, and a blank line after the summary |

- **Mermaid:** at most about ten boxes, with plain words in them. Check that it parses if you can. Use
  `flowchart TD` for more than three boxes in a row: a wide one shrinks until nobody can read it. Quote
  labels that contain punctuation: `A["Read input (JSON)"]`. Don't set colours, because readers use light
  and dark themes. Mark what is new in words, not only by position.
- **Screenshots:** take them from the running change, never mock them up. `gh` can't upload images to a
  description, so ask the user to drag them in and leave a line saying where. Check them for personal data
  first. Don't commit them to the repository for this.
- **Charts:** use a table for fewer than about six numbers.
- Skip a visual that only repeats the text, and decorative badges and emoji.
- Alert boxes such as `> [!WARNING]` work on GitHub but only on newer GitLab versions. Use one at most, for
  something the reader must not miss.
