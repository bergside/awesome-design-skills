---
name: overprint
description: Design data-rich interfaces using Overprint’s print-inspired type, compact tables, coordinated charts and four color palettes.
license: MIT
metadata:
  author: vincentkoc
---

# Overprint

## Mission

Help a reader make a decision from a dense screen. Start with a concrete question such as “Which job delayed this run?” and use fictional records to demonstrate the answer.

## Brand

Think of a print proof. Start with an editorial headline, keep the figures in neat columns and use a hairline to separate related blocks. Reserve the loudest mark for the selected item or a finding that needs attention.

## Style foundations

- Set headings in Geist or a system sans-serif. Use Geist Mono or a system monospace for identifiers, timing and aligned figures. Enable tabular numerals. Choose from 12, 14, 16, 20, 26, 36, 52 and 76 px.
- Use a 4 px spacing unit, 8 px between closely related controls, and 16 or 24 px between groups. Keep fields nearly square. Let the title and surrounding space establish hierarchy.
- Pop uses #fafafa paper, #1f1f1f text, #204ad6 actions and #ebefff highlights. For a Night panel use #100d16 paper, #f4f0f5 text, #d3a4ff actions and #1a0c26 text on those actions.
- Mono suits monochrome reports. Ink suits dark neutral canvases. Take the complete role sets from the [source tokens](https://github.com/vincentkoc/overprint/blob/main/src/tokens.json). Apply the palette to one region at a time.

## Component families

1. **Tables and filters**. Put filters beside a count of matching rows. Make the sort key and direction visible. Align measurements to the right and show their units. Keep the row identifier and primary action visible when space is tight.
2. **Charts and traces**. Use the same identifier in a chart, detail pane and table. Selecting a span changes the detail pane. Switching to a table preserves the selection. Label elapsed time separately from the sum of parallel durations.
3. **Controls and dialogs**. Prefer native buttons, links, inputs and tables. Give each field a persistent label. When a dialog closes, return focus to the invoking control or its nearest surviving neighbor.
4. **Feedback**. Distinguish a real zero from missing data, loading and failure. Offer a useful next step when a filter yields no rows.

## Accessibility

Pair color with a label or marker. Provide keyboard access to every selection and an equivalent table for graphics. Keep focus visible on every surface. Respect reduced motion and forced colors. Verify zoom, narrow widths and long labels. Report any assistive technology checks that remain untested.

## Writing tone

Name the object and the consequence in plain language. Use “Retry 2 jobs” for the action and “2 jobs timed out” for the outcome. Put units alongside the measurement.

## Rules: Do

- Use one primary action per decision.
- Preserve the selected record when switching views.
- Test with invented records, including long names and a missing result.

## Rules: Don't

- Do not use private production data or recreate a customer screen.
- Do not label small bright chart fills with low-contrast text.
- Do not hide a failed request behind an empty chart.

## Quality gates

Show the default, filtered, empty and error states. Follow a record from table to chart and back using only the keyboard. Compare light and dark surfaces at narrow and wide widths. Verify the values against the sample data and explain any aggregation in the chart caption.
