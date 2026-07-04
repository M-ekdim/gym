---
name: High-Performance Kinetic
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1b1b1c'
  surface-container: '#202020'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353535'
  on-surface: '#e5e2e1'
  on-surface-variant: '#c1c6d7'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#303030'
  outline: '#8b90a0'
  outline-variant: '#414754'
  surface-tint: '#adc7ff'
  primary: '#adc7ff'
  on-primary: '#002e68'
  primary-container: '#4a8eff'
  on-primary-container: '#00285b'
  inverse-primary: '#005bc0'
  secondary: '#c8c6c5'
  on-secondary: '#313030'
  secondary-container: '#4a4949'
  on-secondary-container: '#bab8b7'
  tertiary: '#c6c6c7'
  on-tertiary: '#2f3131'
  tertiary-container: '#909191'
  on-tertiary-container: '#282a2a'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#adc7ff'
  on-primary-fixed: '#001a41'
  on-primary-fixed-variant: '#004493'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474646'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353535'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 34px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  caption:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 40px
  xl: 64px
  container-max: 1280px
  gutter: 24px
---

## Brand & Style
The design system is engineered to evoke strength, momentum, and professional-grade performance. It targets a fitness-conscious community that values efficiency and results. 

The style is **Corporate Modern with High-Contrast accents**. It utilizes deep charcoal foundations to create a "sanctuary of focus," allowing vibrant electric blue accents to guide the user's eye toward primary actions and progress metrics. The aesthetic is clean and distraction-free, mirroring the mental state of a high-intensity workout. Whitespace is used strategically to prevent data-heavy training schedules from feeling overwhelming, ensuring the interface feels as agile as the athletes using it.

## Colors
This design system operates natively in a **Dark Mode** environment to minimize eye strain in low-light gym settings and to project a premium, high-energy atmosphere.

- **Primary (Electric Blue):** Used exclusively for high-priority calls to action, active states, and progress indicators. It represents the "pulse" of the brand.
- **Secondary (Charcoal):** The foundational surface color. It provides a sophisticated, non-distracting backdrop that makes typography and imagery pop.
- **Neutral (Slate/Grey):** Used for component backgrounds (cards, inputs) to create subtle depth against the primary background.
- **Functional Colors:** Error red and success green are saturated to remain legible against dark backgrounds, used primarily for form validation and workout completion states.

## Typography
The typography system balances the aggressive, motivational nature of fitness with the functional clarity of a professional tool.

- **Headings:** Montserrat is used in heavy weights (Bold/ExtraBold) to convey stability and power. Tight letter-spacing on display sizes creates a compact, impactful look.
- **Body:** Inter provides maximum legibility for class descriptions, trainer bios, and data tables. Its neutral tone ensures that the "information" doesn't compete with the "inspiration" of the headings.
- **Labels:** Small labels and "Overlines" use uppercase with increased letter-spacing to create a technical, categorized feel, reminiscent of industrial equipment labeling.

## Layout & Spacing
The layout follows a **Fluid Grid** logic based on an 8px square rhythm. This ensures mathematical harmony across all components.

- **Desktop:** 12-column grid with 24px gutters. Content is centered in a 1280px container.
- **Tablet:** 8-column grid with 20px gutters and 24px side margins.
- **Mobile:** 4-column grid with 16px gutters and 16px side margins.

Spacings should be generous around hero sections (64px+) to allow the brand imagery to breathe, while data-dense areas like "Workout Logs" should use tighter increments (12px or 24px) to keep information visible without excessive scrolling.

## Elevation & Depth
In this dark-themed design system, depth is communicated through **Tonal Layering** and **Subtle Inner Glows** rather than heavy drop shadows.

- **Level 0 (Background):** #121212 - The canvas.
- **Level 1 (Cards/Surfaces):** #1E1E1E - Used for the primary container of content. These feature a 1px border of #2C2C2C to define the edges clearly.
- **Level 2 (Modals/Popovers):** #262626 - The highest elevation, utilizing a soft, 20% opacity black shadow with a 16px blur to separate it from the background surfaces.

Avoid traditional "fuzzy" shadows. Instead, use thin, high-contrast borders or slight shifts in luminosity to indicate interactivity and hierarchy.

## Shapes
The shape language is **Rounded**, striking a balance between the "hard" nature of gym equipment and the "human" aspect of the community. 

A corner radius of 0.5rem (8px) is the standard for most components, providing a professional, modern feel. For larger containers like hero cards or pricing panels, use `rounded-lg` (16px) to soften the visual impact. This consistency reflects the precision of the brand while remaining approachable.

## Components
- **Buttons:**
  - *Primary:* Solid Electric Blue background with White bold text. High-contrast, high-energy.
  - *Secondary:* Transparent background with a 2px Electric Blue border.
  - *Ghost:* White text with no background, used for less critical actions.
- **Cards:** Use a #1E1E1E background. Headers within cards should use the accent color for icons or titles to maintain energy. For pricing, use a subtle vertical gradient (Electric Blue to Transparent) on the left edge of the "Recommended" plan.
- **Input Fields:** Darker than the card surface (#121212), with a 1px border. When focused, the border glows Electric Blue.
- **Chips:** Small, rounded-full badges for "Intensity Levels" (e.g., High, Moderate, Low) using low-opacity versions of success/warning/error colors.
- **Lists:** Clean, horizontal rows with 1px dividers. Use chevrons to indicate drill-down actions in class schedules.
- **Iconography:** Use a "Linear" or "Stroke" icon set (2px stroke weight) to match the crispness of the Montserrat typeface. Icons should be monochrome white, turning Electric Blue on hover or active states.