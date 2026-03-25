# Design System Strategy: High-End Editorial

## 1. Overview & Creative North Star
The Creative North Star for this design system is **"The Digital Atelier."** 

This experience must transcend the transactional nature of e-commerce. It is a high-end digital gallery designed to feel like a private viewing of a luxury collection. To move beyond the "template" look, the design system utilizes intentional asymmetry—overlapping text over high-resolution imagery and generous, breathable white space. We are not building a shop; we are curating a mood. The focus is on tactile quality, fine lines, and the quiet confidence of "Pure White" and "Deep Black."

## 2. Colors
Our palette is rooted in absolute contrast, supported by a sophisticated range of architectural greys to provide depth without clutter.

### Palette Roles
- **Primary (#000000):** Used for critical branding elements and high-impact "Book an Appointment" CTAs.
- **Secondary (#B22A2E):** Reserved exclusively for soft alerts or subtle highlights that require immediate attention.
- **Surface (#F9F9F9):** Our base "canvas." It provides a warmer, more premium feel than a clinical pure white.
- **Surface-Container-Lowest (#FFFFFF):** Used for elevated cards or floating elements to create a subtle "pop" against the surface.

### The "No-Line" Rule
Traditional 1px borders are strictly prohibited for sectioning. Differentiation between sections must be achieved through background shifts. For example, a `surface-container-low` section should sit directly against a `surface` background. The eye should perceive the change in depth through color, not a hard structural line.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. Use `surface-container` tiers (Lowest to Highest) to define importance. A `surface-container-highest` (#E2E2E2) element should be reserved for the most interactive or distinct components, such as a contact modal, nesting it within a `surface-container-low` (#F3F3F3) environment.

### The "Glass & Gradient" Rule
To add "soul" to the minimalist palette, use Glassmorphism for floating contact buttons (WhatsApp). Apply `surface` colors at 80% opacity with a `backdrop-filter: blur(20px)`. 

## 3. Typography
Typography is the primary voice of the brand. We pair the authority of a classic serif with the modern precision of a geometric sans-serif.

*   **Display & Headline (Noto Serif):** These are our "Editorial Hooks." Use large scales (`display-lg` at 3.5rem) for collection names. The serif conveys heritage, craftsmanship, and luxury.
*   **Title & Body (Plus Jakarta Sans):** These are our "Information Carriers." The geometric sans-serif ensures legibility for dress descriptions and appointment details. 
*   **Hierarchy Tip:** Never center-align all text. Use asymmetric alignments (e.g., a left-aligned headline with a right-aligned label) to break the standard grid and mimic high-fashion magazine layouts.

## 4. Elevation & Depth
Depth is achieved through Tonal Layering. We avoid heavy shadows in favor of "ambient light."

*   **The Layering Principle:** Place a `surface-container-lowest` card on a `surface-container-low` section. This creates a soft, natural lift that feels like stacked fine paper.
*   **Ambient Shadows:** For floating elements like the "WhatsApp Contact" button, use a shadow with a blur of 40px and 4% opacity, using a tinted version of `on-surface` (#1A1C1C). It should feel like a ghost of a shadow, not a dark drop.
*   **The "Ghost Border" Fallback:** If containment is required for accessibility, use a "Ghost Border": the `outline-variant` token (#CFC4C5) at 15% opacity. Never use a 100% opaque border.
*   **Roundedness:** All corners must be **0px**. Sharp, clean angles are a non-negotiable hallmark of this brand's high-end, architectural aesthetic.

## 5. Components

### Buttons
*   **Primary (Book an Appointment):** `primary` background (#000000) with `on-primary` text (#FFFFFF). Sharp 0px corners. Use `primary-container` (#1B1B1B) for the hover state with a subtle 0.5s transition.
*   **Tertiary (WhatsApp):** No background. Use a `label-md` weight with a "Ghost Border" bottom-line only.

### Inputs (Appointment Form)
*   **Text Fields:** No background. Use a 1px "Ghost Border" on the bottom only. Labels should use `label-sm` in all caps with 0.1rem letter spacing to evoke a premium feel.
*   **Error State:** Use `error` (#BA1A1A) text but keep the bottom border at 50% opacity to maintain the minimalist aesthetic.

### Cards & Lists
*   **The No-Divider Rule:** Explicitly forbid horizontal divider lines. Use `spacing-8` (2.75rem) or `spacing-10` (3.5rem) to separate dress items. 
*   **Imagery:** Images must be the hero. Text should sit in the `surface-container-low` margins or overlap the image slightly with a `surface-container-lowest` background at 90% opacity.

### Appointment Scheduler
*   Use a `surface-container-lowest` background for the calendar grid. Highlight selected dates with a `primary` (#000000) square background and `on-primary` text.

## 6. Do's and Don'ts

### Do
*   **DO** use extreme vertical whitespace (e.g., `spacing-20`) between different dress collections.
*   **DO** use high-resolution, editorial-style photography where the subject is off-center.
*   **DO** use "Pure Black" (#000000) for all typography on light backgrounds to ensure high-contrast authority.

### Don't
*   **DON'T** use rounded corners (0px is the rule).
*   **DON'T** use a shopping cart icon. This is a bespoke service, not a supermarket.
*   **DON'T** use standard "Grey" (#808080). Use the specific tonal tokens like `on-surface-variant` (#4C4546) to keep the palette sophisticated and intentional.
*   **DON'T** use "Click Here" buttons. Use "Inquire via WhatsApp" or "Reserve Your Consultation."