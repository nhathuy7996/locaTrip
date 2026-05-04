# Design System Strategy: The Kinetic Traveler

## 1. Overview & Creative North Star
The "Kinetic Traveler" is a design system that rejects the polished, invisible interfaces of the modern web in favor of high-impact, editorial confidence. Our Creative North Star is **"Structural Expressionism."** 

By leveraging the raw, unyielding principles of Neo-Brutalism, this system treats every trip-planning element—from flight details to itinerary cards—as a bold architectural block. We break the "template" look through intentional asymmetry: elements should feel as though they are physically stacked on the screen, with heavy shadows and "hard-ink" borders that provide an undeniable sense of tactility and permanence. This is not just a tool; it is a digital scrapbook that feels as heavy and vibrant as the travel experience itself.

---

## 2. Colors
Our palette is high-voltage and uncompromising. It uses extreme contrast to guide the user's eye and define the physical weight of the interface.

- **Primary Identity:** The use of `primary_container` (#FFD709) is your primary "highlighter." Use it for the most critical actions and active states.
- **Surface Hierarchy & Nesting:** Instead of standard grey shadows, we use the `surface-container` tiers to create "pockets" of information. 
    - **Base Layer:** `surface` (#F6F6F6).
    - **Nesting:** To differentiate sections (like a "Day 1" vs "Day 2" itinerary), place a `surface_container_low` card on the base.
- **The "No-Line" Rule for Layout:** Prohibit 1px solid borders for sectioning large areas of the screen. Boundaries between major content blocks must be defined by a background shift (e.g., a `surface_container_highest` header sitting on a `surface` body). 
- **The Brutalist Border Rule:** While layout sections use tonal shifts, **interactive components** (buttons, cards, inputs) must use a 3px to 4px solid `on_surface` (#2D2F2F) border.
- **Signature Textures:** For Hero sections or large Trip Cards, use a subtle linear gradient transitioning from `primary` (#6C5A00) to `primary_container` (#FFD709) at a 45-degree angle to add a "metallic ink" sheen that elevates the flat Neo-Brutalist aesthetic.

---

## 3. Typography
We use **Space Grotesk** across all scales to maintain a technical, utilitarian, yet humanistic feel.

- **Display & Headlines:** Use `display-lg` and `headline-lg` for destination names. These should be set in All-Caps with tight letter-spacing (-2%) to mimic high-end editorial magazines.
- **Titles:** `title-lg` and `title-md` serve as the "labels" for your structural blocks. They represent the "What" and "Where" of the trip.
- **Body & Labels:** `body-md` is for descriptions. Use `label-md` for metadata (flight numbers, times). 
- **Hierarchy through Weight:** The contrast between a Bold `headline-sm` and a Regular `body-md` is what creates the "Neo-Brutal" punch. Never use medium weights when a bold one will suffice.

---

## 4. Elevation & Depth
In this system, depth is not an illusion of light; it is a physical displacement.

- **The Hard Shadow:** Forget soft, ambient blurs. For components requiring "lift," use a **Hard Drop Shadow**. This is a solid offset of 4px-8px using `on_surface` at 100% opacity. It should look like a black block peeking out from behind the element.
- **Tonal Layering:** For non-interactive depth, stack surface tokens. An input field should use `surface_container_lowest` (Pure White) against a `surface_container` background to "recede" into the page.
- **Glassmorphism & Depth:** For floating navigation bars or "Quick Add" modals, use a semi-transparent `surface_bright` with a 20px backdrop-blur. This "frosted glass" effect prevents the heavy black borders from feeling too claustrophobic, allowing the vibrant trip photos to peek through.
- **The "Ghost Border" Fallback:** In rare cases where a 4px black border is too heavy (e.g., secondary metadata chips), use a "Ghost Border": the `outline_variant` token at 20% opacity.

---

## 5. Components

### Buttons
- **Primary:** `primary_container` background, 4px black border, sharp corners (`roundedness: none`), and a 4px black hard shadow.
- **Secondary:** `surface_container_lowest` (White) background, 4px black border, no shadow.
- **Interaction:** On hover/active, the shadow should disappear as if the button has been physically pressed into the page (Translate Y: 4px).

### Cards (The "Trip Block")
- Do not use divider lines. Separate "Flight," "Hotel," and "Activity" cards using a `DEFAULT` (0.25rem) corner radius and a `surface_container_high` background color.

### Inputs
- Background: `surface_container_lowest`.
- Border: 3px solid `on_surface`.
- Focus State: Background shifts to `primary_fixed_dim` with a 6px hard shadow.

### Selection Chips
- Use the `full` roundedness scale (pills). Unlike cards, chips should be high-contrast: `secondary_container` with `on_secondary_container` text.

### Additional Trip Planner Components
- **The Timeline Spine:** Use a thick 6px vertical line (`on_surface`) to connect itinerary items, creating a "map" feel.
- **Weather/Status Badge:** Small blocky squares with `error_container` (#F95630) for alerts, using the same thick borders.

---

## 6. Do's and Don'ts

### Do:
- **Be Bold with Whitespace:** Use massive gaps (from the Spacing Scale) between blocks to let the heavy borders "breathe."
- **Embrace Asymmetry:** It is okay if a "Save" button is wider than an "Icon" button next to it. Intentional "misalignment" adds to the Neo-Brutal charm.
- **Use High-Contrast Pairs:** Always place `on_primary_container` text on `primary_container` backgrounds.

### Don't:
- **No 1px Lines:** Never use thin grey lines for dividers. Use background color shifts or thick 4px black lines only.
- **No Soft Shadows:** Avoid 20% opacity grey blurs. They look "cheap" in this system. Use hard offsets or tonal layering.
- **No Rounding Everything:** Keep most corners sharp (`none` or `sm`). Only use `full` for interactive chips or "Close" buttons.
- **Don't Over-decorate:** Let the typography and the 4px borders do the work. Avoid unnecessary icons if the text is strong enough.