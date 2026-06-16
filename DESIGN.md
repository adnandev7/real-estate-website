---
name: Aurelian Estates
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f3f3'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#444748'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f1f1f1'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1c1b1b'
  on-primary-container: '#858383'
  inverse-primary: '#c8c6c5'
  secondary: '#515f78'
  on-secondary: '#ffffff'
  secondary-container: '#d2e0fe'
  on-secondary-container: '#55637d'
  tertiary: '#735c00'
  on-tertiary: '#ffffff'
  tertiary-container: '#cca730'
  on-tertiary-container: '#4f3e00'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474746'
  secondary-fixed: '#d6e3ff'
  secondary-fixed-dim: '#b9c7e4'
  on-secondary-fixed: '#0d1c32'
  on-secondary-fixed-variant: '#39475f'
  tertiary-fixed: '#ffe088'
  tertiary-fixed-dim: '#e9c349'
  on-tertiary-fixed: '#241a00'
  on-tertiary-fixed-variant: '#574500'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 72px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-xl:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-xl-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.1em
  button:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-x-desktop: 80px
  margin-x-mobile: 20px
  section-gap-desktop: 160px
  section-gap-mobile: 80px
---

## Brand & Style

The design system is engineered for the ultra-high-net-worth real estate market, where trust, discretion, and timeless elegance are paramount. The brand personality is authoritative yet welcoming, positioning the product as a curator of exclusive architectural masterpieces rather than a mere listing service.

The design style utilizes **Modern Minimalism** infused with **Subtle Glassmorphism**. By combining high-contrast editorial typography with translucent, layered surfaces, the UI evokes the feeling of a high-end physical portfolio. Large-scale imagery is treated as the primary interface element, supported by a structured grid that feels spacious and deliberate. Every interaction should feel effortless and fluid, mirroring the white-glove service expected in the luxury sector.

## Colors

The palette is anchored by **Charcoal Black** for primary text and structural elements, providing a grounded, prestigious foundation. **Off-White** serves as the primary canvas, ensuring the interface feels airy and expansive. 

**Luxury Gold** is used sparingly as a "surgical" accent—reserved for high-value calls to action, active states, and premium signifiers. **Deep Navy Blue** provides depth to secondary sections and footers, offering a subtle shift in atmosphere without breaking the sophisticated tone. The **Soft Gray** is utilized for dividers and subtle borders, maintaining structure without introducing visual noise.

## Typography

This design system employs a classic high-contrast pairing. **Playfair Display** provides the editorial "hook," used for property titles and section headers to convey heritage and sophistication. Tight letter-spacing on larger headings ensures they feel cohesive and impactful.

**Inter** handles all functional and descriptive text. Its neutral, systematic nature ensures maximum legibility for property details and legal text. We use `label-caps` for eyebrows and metadata (e.g., "SQUARE FOOTAGE") to create a clear hierarchy that doesn't compete with the serif headlines.

## Layout & Spacing

The layout follows a **Fixed Grid** approach for large screens to ensure a gallery-like presentation. A 12-column grid is used with generous 160px vertical gaps between sections to allow the eye to rest and focus on one property at a time.

On mobile, the margins tighten significantly, and the grid collapses to a single column, but the vertical "breathability" remains high. Use the `base` unit (8px) for all micro-adjustments, ensuring all padding and margins are multiples of this value to maintain mathematical harmony.

## Elevation & Depth

Depth is achieved through **Glassmorphism** and soft environmental shadows. Surface containers do not use harsh borders; instead, they use a combination of:
1. **Backdrop Blur:** 12px to 20px Gaussian blur on semi-transparent white (80% opacity) for light cards.
2. **Ambient Shadows:** Very soft, large-radius shadows (e.g., `0px 20px 40px rgba(0,0,0,0.04)`).
3. **Inner Stroke:** A 1px translucent white border on the top and left edges of cards to simulate a light-catching glass edge.

This creates a sense of "layered transparency," where the interface feels like it is floating over the high-resolution property photography.

## Shapes

The design system uses **Soft (0.25rem)** roundedness. This subtle curve moves away from the clinical feel of sharp corners while maintaining a professional, architectural rigidity. Large property cards and image containers should use `rounded-lg` (0.5rem) to feel more substantial and tactile. Fully circular "pill" shapes are reserved exclusively for small status tags (e.g., "For Sale").

## Components

### Buttons
Primary buttons use a solid Charcoal Black background with white text, featuring a subtle Gold hover state. Secondary buttons use an "Outlined" style with a 1px Soft Gray border that transitions to Gold on hover. All button labels use the `button` typography role with tracked-out uppercase text.

### Cards
Property cards are the hero of the system. They must utilize the Glassmorphism rules defined in Elevation. Content within cards (price, location) should be clearly separated using the `label-caps` role for secondary details.

### Inputs
Input fields are minimal—only a bottom border of 1px in Soft Gray. On focus, the border transitions to Charcoal Black. Labels should float above the line in `label-caps`.

### Lists & Tables
Property features (beds, baths, etc.) should be presented in a horizontal list with a Soft Gray vertical divider between items. This mimics the clean look of an architectural blueprint or specification sheet.

### Navigation
The header should be "Sticky" with a backdrop blur effect, ensuring the navigation remains accessible without obstructing the visual experience of the property photography.