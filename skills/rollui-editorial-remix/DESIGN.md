# RollUI Editorial Remix — Design Intent & Implementation Notes

Derived from [RollUI](https://github.com/yqy624/RollUI), an open-source offline HTML layout and component remixer stress-tested across 1,150+ continuous layout transforms.

## Core Design Principles
1. **Five-Role Palette Coherence**: Every visual theme derives from five semantic slots (`ink`, `surface`, `accent`, `white`, `edge`), ensuring page backgrounds and card surfaces harmonize automatically.
2. **Macro Layout Variety Without Form Breakage**: Panels mirror left/right or stack into centered editorial columns while form field sequences and `width: 100%` CTAs stay intact.
3. **Deterministic Geometry Guard**: Layout shifts must pass desktop (`1280px`) and mobile (`390px`) overflow, collision, and text-wrap checks before shipping.
