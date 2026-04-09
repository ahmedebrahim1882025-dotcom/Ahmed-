# Design System Document: The Celestial Stillness

## 1. Overview & Creative North Star: "The Digital Sanctuary"
The Creative North Star for this design system is **The Digital Sanctuary**. We are not building a utility app; we are crafting a space for mental retreat. To move beyond the "template" look of modern SaaS, this system rejects the rigid, boxy grid in favor of **Atmospheric Immersion**. 

The goal is to evoke the feeling of a calm night sky. This is achieved through intentional asymmetry—where content breathes and floats—and a departure from traditional UI "containers." By utilizing overlapping elements and a restricted, tonal palette, we create a high-fidelity experience that feels as much like an editorial piece as it does a functional tool.

---

## 2. Colors: Depth & Luminosity
Our palette is rooted in the deep spectrum of midnight. We use indigo not just as a color, but as light itself.

### The Palette (Material Design Tokens)
- **Background:** `#121222` (Midnight Base)
- **Primary:** `#c3c0ff` (Luminous Indigo) | **Primary Container:** `#4f46e5` (The Glow)
- **Surface Tiers:** From `surface_container_lowest` (`#0c0c1d`) to `surface_bright` (`#38374a`).

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders for sectioning content. Boundaries must be defined solely through background color shifts or subtle tonal transitions. For example, a "Focus Timer" card should sit as a `surface_container_low` element against a `surface` background, creating a soft edge rather than a hard line.

### The "Glass & Gradient" Rule
To achieve a "high-fidelity" spiritual vibe, floating elements (like player controls or navigation bars) should utilize **Glassmorphism**. Use semi-transparent `surface_container_high` with a `backdrop-blur` of 20px–40px. 
*   **Signature Textures:** Apply subtle linear gradients to main CTAs (transitioning from `primary` to `primary_container` at a 135° angle). This mimics the soft glow of a horizon and provides "visual soul."

---

## 3. Typography: Modern Editorial
We use **Plus Jakarta Sans** across the entire system. The typeface's geometric clarity provides a "modern feel" while its open counters maintain readability in low-light environments.

*   **Display (lg/md):** Used for "States of Mind" or introspective headings. Use `-0.02em` letter spacing to feel premium and tight.
*   **Headline & Title:** Used for session titles. These should be set with generous line-height (1.4+) to ensure the "Calm" vibe is maintained through whitespace.
*   **Body (lg/md):** For guided meditation descriptions. 
*   **Label:** Small, utility text used sparingly.

**Hierarchy Strategy:** Brand identity is conveyed through extreme scale contrast. Pair a `display-lg` headline with a `body-sm` description to create an editorial, high-end look that feels intentional and curated.

---

## 4. Elevation & Depth: Tonal Layering
Traditional drop shadows feel "dirty" on deep indigo backgrounds. We move beyond them using **The Layering Principle**.

*   **Nesting:** Depth is achieved by "stacking" surface tiers. Place a `surface_container_lowest` card on a `surface_container_low` section to create a "recessed" feel. Place a `surface_bright` element on a `surface` background to create "lift."
*   **Ambient Shadows:** If an element must float, the shadow must be a tinted glow. Use `4f46e5` at 8% opacity with a blur radius of 30px. This simulates light refracting through indigo glass rather than a shadow on a wall.
*   **The Ghost Border Fallback:** If accessibility requires a border, use `outline_variant` at **15% opacity**. Never use 100% opaque borders.
*   **Atmospheric Blur:** Use large, blurred vector shapes of `primary_container` in the background (hidden behind content) to create a sense of deep space and "aura."

---

## 5. Components: Spiritual Primitives

### Buttons
*   **Primary:** A gradient-fill (`primary` to `primary_container`) with `on_primary` text. No border. Roundedness: `full` for a soft, pebble-like feel.
*   **Tertiary:** Text-only with an icon. No container. High-contrast `primary` color for the label.

### Cards & Lists
*   **The "No-Divider" Rule:** Forbid the use of horizontal divider lines. Separate list items using `1.5rem` (xl) vertical spacing or by alternating `surface_container_low` and `surface_container_lowest` backgrounds.
*   **Selection Chips:** Use `secondary_container` for the unselected state and `primary` with a subtle outer glow for the selected state.

### Input Fields
*   **Style:** Minimalist. No bottom line. Use a `surface_container_highest` background with a `md` roundedness. Focus state should trigger a soft `primary` outer glow, not a border thickness change.

### Specialized Components
*   **Breath Pacer:** A large, circular element using `primary_fixed_dim` with a 50% opacity pulse animation.
*   **Progress Rings:** Use `primary` for the active path and `surface_variant` for the track. No hard caps; use rounded ends for a softer flow.

---

## 6. Do’s and Don’ts

### Do:
*   **Do** embrace asymmetry. Center a headline but left-align the body text to create visual tension.
*   **Do** use `primary_container` for "active" or "spiritual" highlights (like a current meditation session).
*   **Do** ensure all text on `background` meets WCAG AA contrast using the `on_surface` color (`#e3e0f8`).

### Don’t:
*   **Don't** use pure black (`#000000`). It kills the depth of the indigo theme.
*   **Don't** use standard Material Design "elevated" shadows. They feel too "app-like" and break the sanctuary vibe.
*   **Don't** cram the screen. If a screen feels busy, increase the spacing scale by one increment. High-fidelity design requires "wasted" space.