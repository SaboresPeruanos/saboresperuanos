---
name: Sazón y Cultura
colors:
  surface: '#fbf9f4'
  surface-dim: '#dbdad5'
  surface-bright: '#fbf9f4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3ee'
  surface-container: '#f0eee9'
  surface-container-high: '#eae8e3'
  surface-container-highest: '#e4e2dd'
  on-surface: '#1b1c19'
  on-surface-variant: '#5b4040'
  inverse-surface: '#30312e'
  inverse-on-surface: '#f2f1ec'
  outline: '#8f6f6f'
  outline-variant: '#e3bebd'
  surface-tint: '#ba1434'
  primary: '#9e0027'
  on-primary: '#ffffff'
  primary-container: '#c41e3a'
  on-primary-container: '#ffdada'
  inverse-primary: '#ffb3b4'
  secondary: '#7c5800'
  on-secondary: '#ffffff'
  secondary-container: '#feb700'
  on-secondary-container: '#6b4b00'
  tertiary: '#1d5900'
  on-tertiary: '#ffffff'
  tertiary-container: '#287400'
  on-tertiary-container: '#8bfd59'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad9'
  primary-fixed-dim: '#ffb3b4'
  on-primary-fixed: '#40000a'
  on-primary-fixed-variant: '#920023'
  secondary-fixed: '#ffdea8'
  secondary-fixed-dim: '#ffba20'
  on-secondary-fixed: '#271900'
  on-secondary-fixed-variant: '#5e4200'
  tertiary-fixed: '#8afd59'
  tertiary-fixed-dim: '#6fdf3e'
  on-tertiary-fixed: '#062100'
  on-tertiary-fixed-variant: '#1a5200'
  background: '#fbf9f4'
  on-background: '#1b1c19'
  surface-variant: '#e4e2dd'
typography:
  display-accent:
    fontFamily: Epilogue
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -1px
  headline-lg:
    fontFamily: Epilogue
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Epilogue
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
  headline-md:
    fontFamily: Epilogue
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
  caption:
    fontFamily: Be Vietnam Pro
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  gutter: 20px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style

This design system is built to celebrate the heart of Peruvian home-cooking: warmth, vibrancy, and authenticity. The brand personality is "The Professional Matriarch"—welcoming and rustic, yet deeply skilled and orderly. It avoids the clinical coldness of modern tech by embracing **Tactile & Organic** elements inspired by Peruvian textiles and markets.

The visual mood evokes the heat of a kitchen and the freshness of a ceviche stand. The design style utilizes high-quality "food porn" photography as the primary atmospheric driver, supported by a UI that feels like a well-kept handwritten recipe book. We leverage subtle paper textures and rich, saturated accents to create an emotional connection with the user, grounding the digital experience in the physical joy of a shared meal.

## Colors

The palette is rooted in the ingredients and heritage of Peru.
- **Deep Red (#C41E3A):** Our primary action color, representing passion and the iconic Rocoto chili. Use this for primary buttons, important headers, and brand flourishes.
- **Golden Mustard (#FFB800):** The soul of the palette, reflecting Ají Amarillo. Used for highlights, ratings, and secondary accents that bring "sunlight" to the UI.
- **Chili Green (#4CBB17):** A vibrant accent for "fresh" indicators, dietary tags (vegan/vegetarian), and success states.
- **Neutral Background (#F9F7F2):** We avoid pure #FFFFFF. This warm off-white creates a parchment-like feel that reduces eye strain and enhances the "homemade" narrative.
- **Deep Charcoal (#2D2926):** Used for body text to ensure high readability without the harshness of pure black.

## Typography

The typography strategy balances character with utility. 
- **Headlines:** We use **Epilogue** for its geometric yet distinctive personality. It provides the "editorial" weight needed for a premium food brand. For special "handcrafted" moments (like pull quotes or signature messages), utilize a custom script font sparingly as an image-based asset or SVG to maintain the personal touch.
- **Body:** **Be Vietnam Pro** was chosen for its contemporary feel and exceptional readability in long-form descriptions (like recipe stories or menu details).
- **Labels:** **Plus Jakarta Sans** provides a friendly, rounded touch to functional elements like price tags and navigation, ensuring the UI remains approachable.

## Layout & Spacing

This design system employs a **Fluid Grid** model to accommodate high-resolution food imagery across all devices. 
- **Desktop:** A 12-column grid with a maximum content width of 1280px. Large margins (64px) allow the white space to frame the photography like a gallery.
- **Mobile:** A 4-column grid with 16px margins.
- **Rhythm:** We use an 8px base scaling system. Spacing should be generous around imagery to let the colors "breathe," while text groupings remain tight (8px-12px) to maintain a sense of information hierarchy. 
- **Composition:** Use asymmetrical layouts where images overlap text containers slightly to create a layered, organic feel rather than a rigid corporate grid.

## Elevation & Depth

To maintain a "home-cooked" and "tactile" feel, we avoid heavy drop shadows and modern glassmorphism.
- **Tonal Layers:** We use subtle shifts in background color (from the parchment neutral to a slightly darker cream) to define sections.
- **Organic Shadows:** For cards and buttons, use very soft, warm-tinted shadows (using the Primary Red at 5% opacity for the shadow color) to make elements look like they are sitting on a kitchen counter.
- **Soft Outlines:** Ingredients and chips use thin, low-contrast borders in a light golden hue (#E6D5B8) to provide definition without the clinical feel of high-contrast black borders.

## Shapes

The shape language is **Rounded (0.5rem base)**. 
Avoid sharp corners entirely, as they feel too aggressive for a hospitality brand. 
- **Standard UI (Inputs, Small Buttons):** 8px (0.5rem) corner radius.
- **Large Cards & Image Containers:** 16px (1rem) corner radius to soften the "food porn" photography.
- **Interactive Chips/Pills:** Use full roundedness (capsule shape) for tags like "Spicy," "Gluten-Free," or "Chef's Choice."

## Components

- **Buttons:** Primary buttons use the Deep Red (#C41E3A) with white text. Secondary buttons use a Golden Mustard border with Deep Charcoal text. All buttons feature a subtle 2px lift on hover.
- **Food Cards:** Images should be the hero, using a 4:3 or 1:1 aspect ratio. Text should be bottom-aligned on a soft gradient overlay or placed on the warm neutral surface below the image.
- **Chips & Tags:** Small capsule shapes used for ingredient highlights. Use the Chili Green (#4CBB17) for freshness/health tags and Golden Mustard for spicy/flavor notes.
- **Input Fields:** Use the warm neutral background with a 1px border in a muted tan. On focus, the border transitions to Primary Red.
- **Lists:** Recipe steps or menu items should use custom bullet points—icons like a small chili pepper or a simple golden dot—to reinforce the cultural theme.
- **Interactive Maps:** Custom-styled maps with warm tones and Deep Red pins for location discovery.