---
name: Modern Industrial Kitchen Management
colors:
  surface: '#f8f9fa'
  surface-dim: '#d9dadb'
  surface-bright: '#f8f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f5'
  surface-container: '#edeeef'
  surface-container-high: '#e7e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#43474c'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#74777d'
  outline-variant: '#c4c6cd'
  surface-tint: '#4e6073'
  primary: '#162839'
  on-primary: '#ffffff'
  primary-container: '#2c3e50'
  on-primary-container: '#96a9be'
  inverse-primary: '#b5c8df'
  secondary: '#944a00'
  on-secondary: '#ffffff'
  secondary-container: '#fc8f34'
  on-secondary-container: '#663100'
  tertiary: '#002d23'
  on-tertiary: '#ffffff'
  tertiary-container: '#004538'
  on-tertiary-container: '#3fba9d'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d1e4fb'
  primary-fixed-dim: '#b5c8df'
  on-primary-fixed: '#091d2e'
  on-primary-fixed-variant: '#36485b'
  secondary-fixed: '#ffdcc5'
  secondary-fixed-dim: '#ffb783'
  on-secondary-fixed: '#301400'
  on-secondary-fixed-variant: '#713700'
  tertiary-fixed: '#82f7d8'
  tertiary-fixed-dim: '#65dabc'
  on-tertiary-fixed: '#002019'
  on-tertiary-fixed-variant: '#005142'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
typography:
  h1:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.5'
    letterSpacing: '0'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
    letterSpacing: '0'
  label-caps:
    fontFamily: Space Grotesk
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  data-mono:
    fontFamily: Space Grotesk
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: '0'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 40px
  xl: 64px
  gutter: 24px
  margin: 32px
---

## Brand & Style
This design system bridges the gap between the high-pressure physical environment of a professional kitchen and the precision of digital management. The aesthetic is **Modern Industrial**: a hybrid style that combines the utility of industrial equipment with the sleekness of modern SaaS.

The target audience consists of chefs, kitchen managers, and prep staff who require immediate clarity under harsh lighting and fast-paced conditions. The UI evokes a sense of **rugged reliability** and **surgical precision**. It avoids decorative flourishes in favor of structural integrity, high-contrast readability, and a systematic layout that feels as organized as a well-run mise en place. 

The visual direction utilizes a "Digital Tool" approach—heavy on data, lean on ornamentation—relying on strong vertical rhythm and robust interactive elements that withstand the cognitive load of a busy service.

## Colors
The palette is rooted in a high-contrast foundation to ensure legibility in steam-filled or brightly lit environments.

- **Primary Text & Headers (#2C3E50):** Deep Charcoal serves as the anchor, providing a weighted, professional feel for all typographic hierarchy and structural lines.
- **Action Orange (#E67E22):** A vibrant, high-energy hue reserved strictly for primary calls to action, active states, and critical interactive paths.
- **Success Teal (#16A085):** A professional, cooling contrast to the orange, used for inventory confirmations, completed prep lists, and positive data trends.
- **Backgrounds & Neutrals:** We use a "Clean White" (#FFFFFF) for primary work surfaces and a "Subtle Steel" (#F8F9FA) for grouping and background layers to reduce eye strain.

## Typography
The typographic system prioritizes functional density. We use **Inter** for its exceptional legibility and neutral tone in body copy and interface instructions. 

For technical data, quantities, and labels, we introduce **Space Grotesk**. Its geometric, slightly technical character reinforces the industrial theme and ensures that numbers (weights, times, temperatures) are distinct from descriptive text. 

- **Headlines:** Set in tight, bold Inter for immediate recognition.
- **Data Labels:** Always uppercase using Space Grotesk to differentiate "metadata" from "user data."
- **Readability:** Line heights are kept generous for body text to allow for quick scanning during active tasks.

## Layout & Spacing
The layout follows a **Fluid Grid** model with a robust 8px base unit. This ensures that the interface scales effectively from tablet-sized kitchen displays to office desktops.

- **Grid:** A 12-column system is used for dashboard layouts, while a 4-column system is used for mobile/handheld inventory scanners.
- **Rhythm:** Vertical spacing is intentionally generous (24px - 40px between sections) to prevent the "wall of data" effect common in legacy kitchen software.
- **Touch Targets:** In kitchen-facing views, all interactive elements must respect a minimum 48px height to accommodate gloved or hurried interactions.

## Elevation & Depth
This design system eschews traditional soft shadows for **Tonal Layers** and **Low-Contrast Outlines**. Depth is communicated through structural layering rather than atmospheric lighting.

- **Surfaces:** The base background is white. Secondary information containers use a 1px solid border (#D5DBDB).
- **Active State Elevation:** Only when an item is being "picked up" or reordered does it gain a subtle, crisp shadow (4px offset, 0% blur, 10% opacity) to mimic a physical object on a stainless steel table.
- **Modals:** Overlays use a heavy 40% opacity Deep Charcoal backdrop to maintain focus on the task at hand.

## Shapes
The shape language is **Soft (0.25rem)**. This "near-sharp" approach maintains the industrial, architectural feel of the kitchen while providing just enough refinement to feel like a modern software product. 

- **Cards & Inputs:** 4px (0.25rem) radius.
- **Primary Buttons:** 4px (0.25rem) radius for a blocky, sturdy appearance.
- **Status Pills:** Fully rounded (pill-shaped) to distinguish them from interactive buttons.

## Components
- **Buttons:** High-contrast blocks. Primary actions use the Vibrant Orange background with white text. Secondary actions use a Deep Charcoal outline with no fill.
- **Cards:** White backgrounds with a 1px #D5DBDB border. Header areas within cards use a subtle #F8F9FA fill to separate titles from content.
- **Data Visualization:** Charts use Success Teal for positive trends and Action Orange for alerts. Use thick stroke weights (3px+) for line graphs to ensure visibility from a distance.
- **Inputs:** Thick 2px borders when focused. Labels are always positioned above the input in "label-caps" style.
- **Status Chips:** Small, high-contrast badges using Teal (Success), Orange (Pending), or Red (Critical/Out of Stock).
- **Inventory Lists:** High-density rows with alternating background colors (Zebra striping) for easy tracking across large tables of data.
- **Kitchen Timers:** Large-format numerals using Space Grotesk, utilizing the full width of their containers for maximum visibility.