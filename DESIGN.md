# Design System Document

## 1. Overview & Creative North Star
**Creative North Star: The Cinematic Curator**

This design system is built to transform a digital portfolio into a high-end editorial experience. Inspired by the motion-heavy, oversized aesthetics of Snellenberg and Radeski, this system rejects the "template" look of the web in favor of cinematic depth and intentional negative space. 

We avoid standard layouts by treating the screen as a canvas for large-scale typography and fluid, high-contrast storytelling. The visual language is defined by deep obsidian backgrounds, sophisticated tonal layering, and an aggressive focus on whitespace that forces the user to focus on a single piece of content at a time. This is not just a UI; it is a premium stage for professional work.

---

## 2. Colors

The color palette is anchored in a monochromatic "Midnight" spectrum, utilizing tonal shifts to create structure without visual clutter.

### The "No-Line" Rule
Traditional 1px solid borders are strictly prohibited for sectioning. Structural boundaries must be defined solely through background color shifts. For example, a card component using `surface-container-low` should sit on a `surface` background. The change in hex value is the only border allowed.

### Surface Hierarchy & Nesting
Instead of a flat grid, we use a stacking principle to define depth:
- **Background (`#131313`):** The foundation of the experience.
- **Surface Container Lowest (`#0e0e0e`):** Used for "recessed" elements or deep backgrounds behind project details.
- **Surface Container High (`#2a2a2a`):** Used for primary interactive project cards to make them "lift" toward the user.

### Glass & Gradient Rule
To ensure the interface feels bespoke and "liquid," floating elements (like navigation bars or tooltips) must use **Glassmorphism**.
- **Tokens:** Use `surface` colors with a 70% opacity and a `20px` backdrop-blur.
- **Visual Soul:** For primary CTAs, use a subtle radial gradient transitioning from `primary` (#ffffff) to `primary-container` (#d4d4d4). This provides a "satin" finish that flat white cannot achieve.

---

## 3. Typography

The typography is the core identity of this system. It is meant to be loud, unapologetic, and editorial.

*   **Headings (Plus Jakarta Sans):** Chosen for its modern, geometric precision. Headings should utilize `display-lg` (3.5rem) and `display-md` (2.75rem) to dominate the viewport. Letter spacing should be tight (-0.02em) to create a "locked" aesthetic.
*   **Body (Inter):** Chosen for its supreme readability at smaller scales. Use `body-lg` (1rem) for descriptions and `body-md` (0.875rem) for metadata.
*   **Hierarchy as Identity:** Use high-contrast scale shifts. A project title in `display-lg` should be immediately followed by a project category in `label-md` to create an intentional, high-fashion tension between elements.

---

## 4. Elevation & Depth

We move away from Material shadows and toward **Tonal Layering**.

*   **The Layering Principle:** Depth is achieved by stacking. Place a `surface-container-high` project card on a `surface-dim` background to create a soft, natural lift.
*   **Ambient Shadows:** If a floating effect is required, shadows must be "Ambient":
    *   **Blur:** 40px - 80px.
    *   **Opacity:** 4% - 6% of the `on-surface` color.
*   **The Ghost Border:** For accessibility on interactive inputs, use a "Ghost Border" using the `outline-variant` token at **15% opacity**. Never use 100% opaque borders.
*   **Motion Transitions:** All surface transitions must use a `cubic-bezier(0.16, 1, 0.3, 1)` easing function to mimic the "weight" of a physical high-end camera shutter or gallery door.

---

## 5. Components

### The "Hello" Loading Sequence
A full-screen overlay using `surface-container-lowest`. Text transitions from "Hello" to "Ciao" to "Hola" using `display-lg` in `primary` (#ffffff). The sequence should end with a vertical slide-up reveal of the hero section.

### Project Cards
- **Construction:** Use `surface-container-low` (#1b1b1b) with a roundedness of `xl` (0.75rem).
- **Styling:** No dividers. Use `Spacing 12` (4rem) of vertical whitespace to separate the project image from the project title. 
- **Interaction:** On hover, the card should scale slightly (1.02x) and the background shift to `surface-container-high`.

### Buttons
- **Primary:** `primary` background with `on-primary` text. Use `full` roundedness. No border.
- **Tertiary (Ghost):** No background. `primary` text. A 10% `outline-variant` border that appears only on hover.

### Input Fields
- **Style:** Underline only. Use `outline-variant` at 30% opacity for the underline. On focus, the line expands to `primary` (#ffffff) with a smooth 300ms transition.

### Lists
- **Rule:** Forbid divider lines. Use `surface-container-lowest` as a background for alternate items or simply increase vertical whitespace (using `Spacing 6`) to denote list separation.

---

## 6. Do's and Don'ts

### Do
*   **Do** use massive amounts of whitespace. If a section feels "full," double the padding.
*   **Do** use asymmetrical layouts. Place a project title on the left and the metadata on the far right to create a dynamic eye-path.
*   **Do** favor motion over static changes. Every hover state should feel like a fluid "swell."

### Don't
*   **Don't** use pure `#000000` for everything. Use the `surface` tokens (`#131313`) to allow for depth perception and "true" dark mode comfort.
*   **Don't** use standard grid gaps. Use the custom Spacing Scale (e.g., `Spacing 16` for section breaks) to maintain the editorial "breath."
*   **Don't** use icons as primary navigation. Rely on `label-md` typography to keep the interface clean and sophisticated.

---
*Director's Note: Remember, minimalism is not the absence of design; it is the presence of intent. Every pixel of whitespace in this system is as important as the typography itself.*