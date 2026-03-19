# Design System: High-End Editorial Japanese Modernism

## 1. Overview & Creative North Star
The Creative North Star for this system is **"The Silent Sanctuary."**

This is not a "wellness app" in the generic sense; it is a digital translation of a high-end *Kenseiin* (Japanese manipulative therapy clinic). The visual language moves beyond standard web templates to embrace the principles of *Ma* (negative space) and *Wabi-sabi* (refined simplicity). 

We break the "template" look through **intentional asymmetry**—placing content off-center to mimic the organic flow of a Japanese garden—and **layered surfaces** that evoke the tactility of fine *Washi* paper. By avoiding harsh borders and rigid grids, we create an experience that feels like an effortless transition from the physical clinic into the digital realm.

---

## 2. Colors
Our palette is rooted in the earth and traditional Japanese pigments, designed to lower the user's heart rate while conveying absolute authority and professional trust.

### Color Roles
- **Primary (`#163328`):** Dark Charcoal-Green. Used for high-level hierarchy and primary text to ensure grounded authority.
- **Primary Container (`#2D4A3E`):** Deep Moss Green. The soul of the brand. Use for hero sections and significant UI backgrounds.
- **Secondary (`#745A27`) & Secondary Container (`#C9A96E`):** Upland Gold. These are used sparingly to denote "healing" and "premium value."
- **Surface (`#FBF9F4`):** Soft Off-White. Mimics natural, unbleached paper. This is our canvas.

### The "No-Line" Rule
**Standard 1px solid borders are strictly prohibited for sectioning.** To define boundaries, designers must use background color shifts. A section using `surface-container-low` should sit adjacent to a `surface` background. The transition itself is the divider.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. Use the `surface-container` tiers to create depth:
1.  **Base:** `surface` (#FBF9F4)
2.  **In-set Content:** `surface-container-low` (#F5F3EE)
3.  **Raised Interactive Elements:** `surface-container-highest` (#E4E2DD)

### The "Glass & Signature Texture" Rule
To add a "signature" polish:
- Use **Glassmorphism** for floating headers or navigation menus. Apply `surface` at 80% opacity with a `20px` backdrop-blur. 
- Apply a subtle linear gradient from `primary` (#163328) to `primary-container` (#2D4A3E) on main CTAs to prevent them from feeling "flat" and digital.

---

## 3. Typography
The typography system is an interplay between the traditional (Serif) and the modern (Sans).

- **Display & Headlines (Noto Serif JP):** These are the "Voice" of the system. Large-scale Serif type represents the heritage of the *Kenseiin*. Use `display-lg` (3.5rem) with generous tracking to create an editorial, high-fashion feel.
- **Body & Titles (Manrope / Noto Sans JP):** For utility and information density. `Manrope` provides a geometric, modern cleanliness that balances the weight of the Serif headlines.
- **Visual Hierarchy:** Headlines should always be `on-surface` (#1B1C19) or `primary` (#163328). Body text uses `on-surface-variant` (#424844) to soften the contrast and improve long-form readability.

---

## 4. Elevation & Depth
In this system, depth is felt rather than seen. We avoid heavy shadows in favor of **Tonal Layering.**

- **The Layering Principle:** Place a `surface-container-lowest` (#FFFFFF) card on a `surface-container-low` (#F5F3EE) background. This creates a "lift" that mimics a sheet of paper resting on a stone surface.
- **Ambient Shadows:** If a floating element (like a modal) is required, use an extra-diffused shadow: `offset: 0 12px`, `blur: 40px`, `color: rgba(22, 51, 40, 0.06)`. Note the use of the `primary` color in the shadow to keep it "natural" and avoid grey "dirtiness."
- **The Ghost Border:** If accessibility requires a stroke, use `outline-variant` (#C1C8C3) at 15% opacity. It should be nearly invisible, acting as a "suggestion" of a boundary.

---

## 5. Components

### Buttons
- **Primary:** Filled `secondary` (#745A27) with `on-secondary` text. Corner radius: `lg` (8px). 
- **Secondary:** Outlined in `primary-container` (#2D4A3E). No fill. Use for "secondary" actions like "Learn More."
- **Tertiary:** Text-only in `primary`. Use a small `secondary` underline (2px) on hover.

### Cards
- **Construction:** No borders. No shadows. Use `surface-container-low` as the base.
- **Spacing:** Use `spacing-6` (2rem) for internal padding to ensure the content "breathes."

### Inputs & Fields
- **Styling:** Underline-only or very subtle `surface-variant` fills. Avoid the "boxed" input look.
- **Error States:** Use `error` (#BA1A1A) with a `surface-container-lowest` background to highlight the field without breaking the serene aesthetic.

### Signature Component: The "Ma" Spacer
Introduce a "Vertical Title" component. A small `label-md` text rotated 90 degrees, acting as a margin marker. This breaks the horizontal grid and reinforces the "Japanese Editorial" look.

---

## 6. Do's and Don'ts

### Do:
- **Use Asymmetric Layouts:** Shift the hero image to the right and the headline to the left, overlapping the edge of the image by `spacing-10`.
- **Embrace White Space:** Use `spacing-24` (8.5rem) between major sections. If it feels like "too much" space, you are likely doing it correctly.
- **Respect the Serif:** Use Noto Serif JP for any text larger than 24px.

### Don't:
- **Don't use 1px Dividers:** Never use a solid line to separate content. Use a background color shift or a `spacing-16` gap.
- **Don't use Fully Black (#000):** Use `primary` or `on-surface` for all "black" elements to maintain tonal depth.
- **Don't Over-round:** Stick to the `lg` (8px) token. Do not use fully rounded "pill" buttons unless it is for a floating action button (FAB).
- **Don't use Generic Icons:** Use ultra-thin (1pt) stroke icons or custom-drawn organic shapes that mimic brush strokes.