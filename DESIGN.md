---
name: Brain Performance Scan
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#45464d'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#76777d'
  outline-variant: '#c6c6cd'
  surface-tint: '#565e74'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#131b2e'
  on-primary-container: '#7c839b'
  inverse-primary: '#bec6e0'
  secondary: '#4648d4'
  on-secondary: '#ffffff'
  secondary-container: '#6063ee'
  on-secondary-container: '#fffbff'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#00201c'
  on-tertiary-container: '#009485'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#e1e0ff'
  secondary-fixed-dim: '#c0c1ff'
  on-secondary-fixed: '#07006c'
  on-secondary-fixed-variant: '#2f2ebe'
  tertiary-fixed: '#62fae3'
  tertiary-fixed-dim: '#3cddc7'
  on-tertiary-fixed: '#00201c'
  on-tertiary-fixed-variant: '#005047'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  display-lg:
    fontFamily: Manrope
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  display-lg-mobile:
    fontFamily: Manrope
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Manrope
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: 0em
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: 0em
  label-caps:
    fontFamily: Manrope
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.1em
  stat-value:
    fontFamily: Manrope
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: -0.02em
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  unit: 8px
  container-padding: 40px
  card-gap: 24px
  section-margin: 80px
  inner-padding: 32px
---

## Brand & Style
The design system is engineered to transform complex neurological data into a premium lifestyle narrative. It targets high-performance individuals who value cognitive longevity, positioning brain health as a sophisticated wellness metric rather than a clinical diagnosis.

The aesthetic follows a **High-End Minimalist** approach with a **Tactile** twist. It draws inspiration from the precision of luxury wearables—combining expansive whitespace with depth-rich elements. The emotional response should be one of "calm clarity"—reducing the anxiety often associated with medical testing through breathable layouts, soft transitions, and a curated editorial feel.

## Colors
The palette is rooted in a "Studio White" environment to maximize legibility and perceived value. 
- **Primary:** A deep Obsidian for authoritative typography.
- **Neural Gradients:** A signature blend of Iris, Amethyst, and Teal represents active "Neural Flow." These should be used sparingly for primary scores and high-level summaries.
- **Surface Tones:** Layers of Ghost Grey and Slate provide structure without the harshness of solid borders.
- **Semantic Status:** Success states use a deep Emerald, while warnings use a soft Amber; both are desaturated slightly to maintain the premium, non-alarmist mood.

## Typography
We utilize **Manrope** for its technical precision and modern geometry. To achieve the "Apple Health" aesthetic, typography must prioritize hierarchy over decorative elements. 

- **Display Text:** Large, bold, and slightly tight on tracking to create a "locked-in" look for hero scores.
- **Body Copy:** Generous line-height (1.6) is mandatory to ensure medical explanations feel approachable and airy.
- **Labels:** Use uppercase with wide tracking (0.1em) for category headers (e.g., "COGNITIVE LOAD") to provide a structural anchor for the data below.

## Layout & Spacing
The layout follows a **Fixed-Width Column** model for desktop (centered 1040px) to mimic a high-end printed report, transitioning to a fluid single column for mobile. 

- **The "Breathe" Principle:** Use significantly more whitespace than a standard SaaS dashboard. Section headers should be separated by 80px to signal a transition in the narrative.
- **Grid:** On desktop, use a 12-column grid. Data visualizations typically span 8 columns, with secondary insights or "The Doctor's Note" spanning the remaining 4 in a side-rail.
- **Padding:** Internal card padding should never drop below 32px to maintain a feeling of luxury.

## Elevation & Depth
Depth is created through **Tonal Layering** and **Soft Ambient Shadows** rather than stark borders.

- **Level 0 (Background):** Pure White (#FFFFFF).
- **Level 1 (Cards):** Soft Grey (#F8FAFC) or a very subtle gradient. Use a 40px blur shadow with 4% opacity to create a "floating" effect.
- **Level 2 (Active Elements/Tooltips):** White background with a more pronounced shadow (12% opacity) to signify interaction.
- **Glassmorphism:** Use backdrop blurs (20px) on sticky navigation headers or modal overlays to maintain a sense of environmental continuity.

## Shapes
The shape language is dominated by **Hyper-Rounded** corners (32px / 2rem for primary cards). This softness counteracts the "clinical" nature of the data, making the app feel more like a wellness companion.

- **Primary Cards:** 32px (2xl).
- **Secondary Buttons/Inputs:** 16px (lg).
- **Progress Bars:** Fully pill-shaped for a modern, fluid aesthetic.
- **Icons:** Use 2px stroke-width with rounded terminals to match the font weight.

## Components
- **The "Score Ring":** A large, thick-stroke radial chart using the neural gradient to display the primary Brain Performance Score. The center of the ring contains the numeric value in `display-lg`.
- **Insight Cards:** Large containers with a subtle vertical gradient. They include an icon, a `label-caps` category, and a narrative summary. Avoid "Raw Data" tables; use "Matrix" views (4x4 grids of soft-colored blocks) to show neural density or activity.
- **Trend Lines:** Ultra-thin (1.5px) lines with "Glow" effects (shadows that match the line color) to show performance over time.
- **Buttons:** Primary buttons use a dark Obsidian background with white text. Secondary buttons are "Ghost" style with a 1px soft-grey border.
- **Chips:** Small, pill-shaped indicators for "Key Strengths" (e.g., "High Focus"). These should use desaturated versions of the status colors.
- **The "Story" Header:** Every section begins with a short, 2-line summary in `body-lg` that interprets the data for the patient before they see the numbers.