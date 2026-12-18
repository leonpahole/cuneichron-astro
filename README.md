# Cuneichron

Cuneichron is a historical atlas and timeline. Its notes connect events, people, and places across time, from the formation of the universe to recorded history.

## How to write historical notes

These instructions apply to anyone creating or editing notes in `src/data/notes/`.

### Shape the note

- Begin with YAML frontmatter. Add `topics`, `locations`, and `people` where relevant.
- Give the note one clear H1 title.
- Use concise introductory paragraphs to establish context.
- Put dated events under `## Timeline`. Use `###` subsection headings to group periods, themes, or people when that improves readability.
- Each `###` heading can have its own overview.
- Use `## Gallery` for images. Put each image in a list item, write descriptive alt text, and include a source link when available.

### What to cover

Include not only wars, rulers, and political events, but also:

- technology
- agriculture
- economy and trade
- religion
- language and writing
- art and architecture
- social organization
- migration
- science
- military organization
- environmental and climatic developments
- important archaeological discoveries or evidence
- major cultural changes

### Write with care

- Use clear, compact prose. Explain why events matter, not only what happened (for example, why did the war start?).
- Keep it relatively high-level. For example, instead of explaining in detail what happened in a battle, the outcome is enough, unless it is important.
- Distinguish established evidence from interpretation, tradition, and disputed claims and state uncertaintly clearly ("according to legend ...")
- Use neutral language, especially for religion, identity, conflict, and politically contested history. Represent differing interpretations fairly.
- Do not invent facts, dates, quotations, sources, or certainty. Check claims against reliable references and preserve uncertainty where sources disagree. Be critical of the source material.
- When a development occurred gradually, describe it as a gradual development rather than inventing a specific “event” date.
- Keep each note focused on its subject and period. Avoid repeating material that belongs in a related note.
- Keep general information out of the time bullets and instead put them in either general overview or a overview of the subsection.
- Prefer multiple concise timeline entries over combining many developments into one long entry.
- Do not create subsections merely to make the timeline look more structured. Use them when they represent a meaningful historical grouping.
- Keep each timeline item short and information-dense. Avoid explanatory paragraphs inside timeline bullets.

### Format dates and timeline events

- Start each timeline bullet with a date, then a colon and the event: `- ~500 BCE: Approximate event description.`
- Use BCE and CE consistently. Mark approximate dates with `~`; use a date range when a development spans a period.
- Supported dates include years and ranges, named months, and seasons, followed by BCE or CE. Deep-time dates can use `thousand`, `million`, or `billion` (for example, `~4.5 billion BCE`). If you need to use something unsupported, flag it to the user so they can add support for it.
- Keep each bullet focused on one event or closely related developments. Split events when they need distinct dates or locations.
- Put explanatory prose in the introduction or beneath a timeline subsection heading, not as an undated timeline bullet.
- A new H2 heading ends the timeline. Use H3 headings for subsections within it.

### For AI agents

Err on the side of producing more candidate events rather than fewer. It is preferable to give me several useful candidates that I can select from than to omit interesting developments in an attempt to be concise.
