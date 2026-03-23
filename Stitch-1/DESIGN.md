# Design System Strategy: The Smithfield Editorial

## 1. Overview & Creative North Star
**Creative North Star: "The Artisanal Monolith"**

This design system rejects the cluttered, "utility-first" aesthetic of generic food service apps. Instead, it draws inspiration from the industrial-meets-refined spirit of Smithfield, Dublin. It treats the digital interface like a high-end lifestyle magazine—wide margins, dramatic typographic scale, and a tactile sense of depth. 

We break the "template" look by using **intentional asymmetry**. Hero images should bleed off-canvas, and text blocks should overlap container edges (using negative spacing from our scale) to create a sense of movement. The goal is "Organic Brutalism": a structure that feels as solid as a poured concrete counter but as warm as a fresh sourdough loaf.

---

## 2. Colors: Tonal Depth & Atmospheric UI
Our palette moves away from stark blacks and whites, opting for the warmth of `surface` (#fcf9f4) and the depth of `primary` (#25160e).

### The "No-Line" Rule
**Explicit Instruction:** Do not use 1px solid borders to define sections. Sectioning must be achieved through background shifts. For example, a "Daily Specials" section should be wrapped in `surface-container-low` (#f6f3ee) to sit subtly against the `background` (#fcf9f4). This creates a sophisticated, "borderless" flow that feels architectural.

### Surface Hierarchy & Nesting
Treat the UI as a series of stacked, fine papers.
*   **Base:** `surface` (#fcf9f4)
*   **Primary Content Area:** `surface-container-low` (#f6f3ee)
*   **Elevated Interaction (Cards):** `surface-container-highest` (#e5e2dd)

### The "Glass & Gradient" Rule
For floating navigation or top bars, use **Glassmorphism**. Apply `surface` at 80% opacity with a `backdrop-blur` of 20px. This allows the "rich espresso" photography to bleed through the interface, maintaining the urban, moody atmosphere. For primary CTAs, use a subtle radial gradient from `primary` (#25160e) to `primary-container` (#3c2a21) to give the button a "baked" tactile richness.

---

## 3. Typography: The Editorial Voice
We pair the intellectual weight of a high-contrast serif with the functional clarity of a modern sans-serif.

*   **Display & Headlines (Newsreader):** Use `display-lg` (3.5rem) for hero statements. The high-contrast serif reflects the "refined" side of the bakery. Use tight letter-spacing (-0.02em) to make it feel authoritative.
*   **Body & Labels (Manrope):** Use `body-lg` (1rem) for descriptions. Manrope’s geometric nature provides the "urban/professional" counter-balance. 
*   **The Signature Move:** Use `label-md` (0.75rem) in all-caps with generous letter-spacing (0.1em) for category tags (e.g., "SENSORY NOTES," "ORIGIN"). This mimics high-end editorial labeling.

---

## 4. Elevation & Depth: Tonal Layering
Traditional drop shadows are too "software-like" for a Dublin coffee shop. We use **Tonal Layering**.

*   **The Layering Principle:** To lift a card, do not add a shadow. Instead, change the token from `surface-container` to `surface-container-highest`. The 2-3% shift in lightness is enough for the human eye to perceive a change in plane without visual "noise."
*   **Ambient Shadows:** If a floating element (like a shopping bag) is required, use a shadow with a 40px blur and 6% opacity. The shadow color must be a tint of `primary` (#25160e), never pure black, to ensure the shadow feels like it’s being cast by warm cafe lighting.
*   **The "Ghost Border" Fallback:** If a container needs more definition (e.g., an input field), use `outline-variant` (#d3c3bd) at **15% opacity**. It should be felt, not seen.

---

## 5. Components: The Signature Kit

### Buttons
*   **Primary:** Background: `primary` (#25160e); Text: `on-primary` (#ffffff). Use `rounded-sm` (0.125rem) for a sharp, architectural look.
*   **Secondary (The Sage Accent):** Background: `secondary-container` (#d6e4ca); Text: `on-secondary-container` (#596752). Use this for "Add to Cart" to evoke the freshness of herbs.

### Cards & Lists
*   **The Divider Ban:** Strictly forbid `<hr>` lines. Use `spacing-8` (2.75rem) of white space or a subtle shift to `surface-container-lowest` (#ffffff) to separate menu items.
*   **Product Cards:** Use `rounded-none` for images but `rounded-sm` for the container to create an intentional, offset look.

### Input Fields
*   Background: `surface-container-low`.
*   Active State: Transition the bottom border to `secondary` (Sage Green) for a quiet, sophisticated focus indicator.

### Additional Component: "The Terroir Chip"
For bakery items, use selection chips with the `tertiary` palette (Terracotta). 
*   Background: `tertiary-container` (#521d15); Text: `on-tertiary-container` (#cf8174). This provides a "warmth" pop against the cool espresso tones.

---

## 6. Do’s and Don’ts

### Do:
*   **Embrace Negative Space:** If a section feels "empty," leave it. High-end design breathes. Use `spacing-20` (7rem) between major content blocks.
*   **Use Asymmetry:** Place a `headline-lg` on the left and a small `body-md` description offset to the right. 
*   **Prioritize Legibility:** Ensure `on-surface-variant` (#4f4540) is used for secondary text to maintain a soft, low-fatigue reading experience.

### Don't:
*   **Don't use Rounded-Full:** Avoid pill-shaped buttons. They are too "tech-startup." Use `rounded-sm` (0.125rem) or `none` to stay true to the urban, Smithfield vibe.
*   **Don't use pure Black:** It kills the "espresso" depth. Always use `primary` (#25160e).
*   **Don't Over-Animate:** Transitions should be slow and linear-out (e.g., 400ms), mimicking the slow pour of a filter coffee rather than a snappy app notification.