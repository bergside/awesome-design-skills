---
name: Overprint
colors:
  primary: "#1F1F1F"
  secondary: "#EBEFFF"
  success: "#006838"
  warning: "#FF6B0A"
  danger: "#A0261B"
  surface: "#FFFFFF"
  text: "#1F1F1F"
  neutral: "#FAFAFA"
typography:
  h1:
    fontFamily: "Geist"
    fontSize: 3.25rem
  body-md:
    fontFamily: "Geist"
    fontSize: 1rem
  label-caps:
    fontFamily: "Geist Mono"
    fontSize: 0.75rem
  sourceScale: "12/14/16/20/26/36/52/76"
rounded:
  sm: 4px
  md: 8px
spacing:
  sm: 8px
  md: 16px
  sourceScale: "4px baseline grid"
---

## Overview

[Overprint](https://github.com/vincentkoc/overprint) takes its visual language from a print studio. A single page can carry a large headline and a fine-grained table without giving every number a separate card.

## Style foundations

Use the same row height and baseline for items a reader compares. Set continuous text in Geist and reserve Geist Mono for identifiers and figures. Use system equivalents when the fonts are unavailable.

## Colors

The front matter describes Pop. Orange is an illustration and warning marker. Put warning text in a high-contrast ink beside it. Use blue (#204ad6) for links and focus. Pair Night’s lilac control (#d3a4ff) with dark text (#1a0c26). Use the [canonical roles](https://github.com/vincentkoc/overprint/blob/main/src/tokens.json) for Mono and Ink.

## Example

A proof queue starts with “2 jobs need stock”. Show the affected jobs in a table with edition, stock, sheet count and status columns. Selecting a row reveals the missing stock and an “Assign stock” action. On a narrow screen move secondary details below the edition, keep the status visible and preserve the selection after closing the detail view.

Use a text label as well as a marker for each status. When the last job is resolved, replace the action with “All jobs have stock” and keep a route back to the full queue.
