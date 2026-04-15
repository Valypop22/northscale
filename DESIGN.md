# Design System Strategy: The Nordic Monolith

## 1. Overview & Creative North Star
This design system is built upon the concept of **"The Nordic Monolith."** It represents a departure from the cluttered, grid-locked agency websites of the past, leaning instead into the architectural confidence of Danish minimalism. We are not just building a website; we are curate a high-end digital gallery.

The "Nordic Monolith" identity is defined by three pillars:
*   **Intentional Asymmetry:** We break the standard 12-column predictability. Elements are offset to create a sense of movement and "editorial" flow, reminiscent of a high-end fashion magazine.
*   **The Power of the Void:** Large expanses of `#131313` (surface) are not "empty space"—they are active design elements that focus the user’s eye on what truly matters.
*   **Tonal Depth:** Instead of using shadows to create depth, we use light. We layer containers of slightly varying values to create a "stacked glass" effect that feels tactile and premium.

## 2. Colors & Surface Philosophy
The palette is rooted in deep blacks and tech-forward blues. To achieve an "Apple-level" finish, we must be disciplined in how these are applied.

### The "No-Line" Rule
Traditional UI relies on 1px borders to separate content. **In this design system, 1px solid borders are strictly prohibited for sectioning.** 
Boundaries must be defined through:
1.  **Background Shifts:** Transitioning from `surface` (#131313) to `surface_container_low` (#1c1b1b).
2.  **Negative Space:** Using a minimum of 120px vertical padding between sections to imply a change in context.

### Surface Hierarchy & Nesting
Think of the UI as physical layers of obsidian. 
*   **Base Layer:** `surface_container_lowest` (#0e0e0e) for the most recessed areas.
*   **Section Layer:** `surface` (#131313) for standard page backgrounds.
*   **Content Layer:** `surface_container` (#201f1f) for cards or highlighted blocks.
*   **Interaction Layer:** `surface_container_highest` (#353534) for hover states and active elements.

### Signature Textures (Glassmorphism)
To inject "soul" into the dark interface, use **Glassmorphism** for floating elements like Navigation Bars or Tooltips. Apply `surface_variant` at 60% opacity with a `20px` backdrop-blur. This allows the primary accent colors to bleed through subtly, softening the composition.

## 3. Typography: Editorial Authority
We utilize **Inter** to achieve a modern, Swiss-inspired aesthetic. The hierarchy is extreme to ensure a clear "North Scale" voice.

*   **Display (The Statement):** Use `display-lg` (3.5rem) for hero statements. Tracking should be set to `-0.02em` with a `bold` weight to feel like a physical headline.
*   **Headline (The Narrative):** `headline-lg` (2rem) serves as the entry point for service sections. 
*   **Body (The Detail):** `body-lg` (1rem) is the workhorse. It must remain clean with a generous line-height (1.6) to ensure readability against the dark background.
*   **Labels (The Utility):** `label-md` (0.75rem) should always be uppercase with `+0.05em` letter spacing to act as "functional jewelry" for the UI.

## 4. Elevation & Depth
We eschew traditional "drop shadows" for **Tonal Layering**.

*   **The Layering Principle:** Place a `surface_container_high` card on a `surface` background. The subtle 4-5% shift in gray creates a more sophisticated lift than a black shadow ever could.
*   **Ambient Shadows:** If a floating effect is required (e.g., a modal), use a shadow color tinted with our primary navy: `rgba(26, 58, 107, 0.2)` with a `40px` blur and `0px` offset. This mimics natural light passing through blue-tinted glass.
*   **The "Ghost Border":** For service cards where a boundary is needed for accessibility, use the `outline_variant` token at **15% opacity**. It should be felt, not seen.

## 5. Components

### Premium Buttons
*   **Primary:** Background: `primary` (#abc7ff), Text: `on_primary` (#0c2f60). Use `full` (9999px) roundedness. This high-contrast pill is the only "loud" element on the page.
*   **Secondary:** Background: `primary_container` (#1a3a6b), Text: `on_primary_container`. Subtle, authoritative.
*   **Tertiary:** No background. Text: `primary`. Underlined with a 1px offset that expands on hover.

### Minimalist Service Cards
*   **Structure:** No borders. Background: `surface_container_low`.
*   **Interaction:** On hover, the background transitions to `surface_container_high`, and the "Ghost Border" opacity increases to 30%.
*   **Spacing:** Use `xl` (0.75rem) internal padding to give the icons and `title-lg` text room to breathe.

### Sleek Contact Form
*   **Inputs:** Forgo the four-sided box. Use a bottom-border only (`outline_variant` at 40% opacity). 
*   **Focus State:** The bottom border transforms into a 2px `secondary` (#a0caff) highlight, and the label floats upward using `label-sm`.
*   **Error State:** Use `error` (#ffb4ab) only for the helper text; do not turn the entire input red, which breaks the premium feel.

### Additional Component: The "Scale" Loader
For page transitions, use a thin 2px horizontal bar in `tertiary` (#98cbff) that spans the top of the viewport. It signals precision and performance.

## 6. Do's and Don'ts

### Do:
*   **Use extreme whitespace.** If you think there is enough padding, add 24px more.
*   **Mix weights.** Pair a `display-lg` (Bold) headline with a `body-md` (Regular) subtext for maximum contrast.
*   **Align to a baseline.** Ensure typography sits on a strict 4px or 8px grid to maintain Danish architectural rigor.

### Don't:
*   **Don't use pure white (#FFFFFF) for body text.** Use `on_surface_variant` (#c4c6d0) to reduce eye strain and maintain a "midnight" mood.
*   **Don't use standard dividers.** Never use a horizontal line to separate content. Use a background color shift or a vertical jump in the spacing scale.
*   **Don't use "stock" icons.** All icons must be thin-stroke (1px or 1.5px) and use the `primary` (#abc7ff) color token.