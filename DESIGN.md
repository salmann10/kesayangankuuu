---
name: Eternal Bloom
colors:
  surface: '#fbf9f5'
  surface-dim: '#dbdad6'
  surface-bright: '#fbf9f5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3ef'
  surface-container: '#efeeea'
  surface-container-high: '#eae8e4'
  surface-container-highest: '#e4e2de'
  on-surface: '#1b1c1a'
  on-surface-variant: '#584141'
  inverse-surface: '#30312e'
  inverse-on-surface: '#f2f0ed'
  outline: '#8c7071'
  outline-variant: '#e0bfbf'
  surface-tint: '#af2b3e'
  primary: '#570013'
  on-primary: '#ffffff'
  primary-container: '#800020'
  on-primary-container: '#ff828a'
  inverse-primary: '#ffb3b5'
  secondary: '#7b5455'
  on-secondary: '#ffffff'
  secondary-container: '#fecbcb'
  on-secondary-container: '#7a5354'
  tertiary: '#4a1521'
  on-tertiary: '#ffffff'
  tertiary-container: '#652b36'
  on-tertiary-container: '#e2939e'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdada'
  primary-fixed-dim: '#ffb3b5'
  on-primary-fixed: '#40000b'
  on-primary-fixed-variant: '#8e0f28'
  secondary-fixed: '#ffdad9'
  secondary-fixed-dim: '#ecbaba'
  on-secondary-fixed: '#2f1314'
  on-secondary-fixed-variant: '#613d3e'
  tertiary-fixed: '#ffd9dd'
  tertiary-fixed-dim: '#ffb2bc'
  on-tertiary-fixed: '#3a0915'
  on-tertiary-fixed-variant: '#70343e'
  background: '#fbf9f5'
  on-background: '#1b1c1a'
  surface-variant: '#e4e2de'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: DM Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: DM Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: DM Sans
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1.0'
    letterSpacing: 0.1em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-max: 1200px
  gutter: 24px
  margin-mobile: 20px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
  section-gap: 80px
---

## Brand & Style

The design system is crafted to celebrate Wirdad Hifa’s 19th birthday with a narrative of timeless elegance and warmth. The brand personality is "Poetic Sophistication"—it is sentimental without being kitsch, and high-end yet deeply personal. The target audience includes close friends and family, requiring an interface that feels like a digital keepsake.

The visual style is a fusion of **Glassmorphism** and **Minimalism**. It utilizes translucent layers to mimic frosted rose-quartz, creating a sense of depth and ethereal beauty. Interactive elements should feel "weightless," with subtle floating animations (hearts, stars, or flower petals) to evoke a dreamlike, celebratory atmosphere.

## Colors

The palette is anchored in a romantic, tonal range. **Deep Burgundy** (#800020) serves as the primary accent for critical text and call-to-actions, providing an authoritative and sophisticated contrast. **Soft Pink** (#F4C2C2) and **Rose Gold** (#B76E79) are used for decorative elements, gradients, and subtle UI highlights. The background is a warm **Cream** (#FFFDF9) to prevent the clinical feel of pure white and enhance the "paper-like" quality of a birthday card.

Use semi-transparent variations of the secondary color for glassmorphism backgrounds, typically at 40-60% opacity with a high backdrop blur.

## Typography

This design system uses a high-contrast typographic pairing. **Playfair Display** provides a literary, editorial feel for headings, capturing the romantic essence of the celebration. It should be used for Wirdad’s name, dates, and section titles.

**DM Sans** is used for all functional and body text. Its low-contrast, geometric forms remain highly legible over textured or blurred backgrounds. On mobile, display sizes are aggressively reduced to ensure poetic line breaks aren't lost on narrow screens.

## Layout & Spacing

The layout follows a **Fluid Grid** model with generous vertical breathing room. Content is centered to create a focused, storytelling experience. 

- **Mobile:** Single column with 20px side margins. Elements are stacked vertically with a 16px (stack-md) rhythm.
- **Desktop:** A maximum container width of 1200px. Sections are separated by large 80px gaps to allow the floating background elements to "breathe" between content blocks.
- **Alignment:** Use asymmetrical placement for images and text blocks occasionally to mimic a scrapbook or high-end fashion editorial.

## Elevation & Depth

Depth is achieved through **Glassmorphism** rather than traditional shadows. 
- **Surfaces:** Floating cards use a `backdrop-filter: blur(12px)` with a semi-transparent white or soft pink border (1px).
- **Shadows:** Where shadows are necessary (e.g., primary buttons), use "Ambient Shadows"—extremely soft, blurred shadows with a slight Burgundy tint (#800020 at 5% opacity) to maintain warmth.
- **Z-Index:** Floating decorative elements (stars/hearts) should exist on two planes: one behind the content and one slightly in front of it to create a parallax effect during scrolling.

## Shapes

The shape language is "Rounded" to reflect friendliness and grace. Standard cards and containers use a 0.5rem (8px) radius, while larger interactive panels use 1rem (16px). Avoid sharp corners entirely to maintain the soft, sentimental aesthetic. Buttons and chips may lean toward pill-shaped (rounded-xl) to emphasize touch-friendliness on mobile.

## Components

### Buttons
- **Primary:** Deep Burgundy background, white text, pill-shaped. Interaction: A subtle scale-up effect (1.05x) and a soft glow on hover.
- **Secondary:** Transparent with a 1px Rose Gold border and semi-transparent Rose Gold fill.

### Cards
- **The "Keepsake" Card:** Glassmorphic background, 1px border-stroke in cream, used for birthday messages, photos, or timeline events. 

### Inputs
- Underlined style or softly rounded fields with a cream background. The focus state should use a Rose Gold glow.

### Interactive Elements
- **Floating Icons:** Heart and Star SVGs with a "float" animation (slight Y-axis oscillation and rotation).
- **The Countdown:** Large Playfair Display numerals with a slight Burgundy-to-Rose Gold gradient.

### Lists & Timelines
- Vertical timelines using a thin Rose Gold line and Burgundy dots to represent milestones in Wirdad's 19 years.