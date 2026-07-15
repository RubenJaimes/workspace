---
name: Obsidian Framework
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1b1b1b'
  surface-container: '#1f1f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#c4c7c8'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#303030'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c6c6c7'
  primary: '#ffffff'
  on-primary: '#2f3131'
  primary-container: '#e2e2e2'
  on-primary-container: '#636565'
  inverse-primary: '#5d5f5f'
  secondary: '#c8c6c5'
  on-secondary: '#313030'
  secondary-container: '#474746'
  on-secondary-container: '#b7b5b4'
  tertiary: '#ffffff'
  on-tertiary: '#2f3131'
  tertiary-container: '#e2e2e2'
  on-tertiary-container: '#636565'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c7'
  on-primary-fixed: '#1a1c1c'
  on-primary-fixed-variant: '#454747'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#131313'
  on-background: '#e2e2e2'
  surface-variant: '#353535'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 72px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  display-lg-mobile:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.02em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.05em
spacing:
  container-max: 1440px
  gutter: 1.5rem
  margin-mobile: 1.25rem
  margin-desktop: 4rem
  section-gap: 8rem
  element-gap: 1rem
---

## Brand & Style
This design system centers on high-utility minimalism, designed specifically for professional photography portfolios where the UI acts as a silent frame for the content. The brand personality is serious, direct, and uncompromisingly modern. By stripping away ornamental flourishes, the design system forces the viewer’s focus onto the imagery. 

The aesthetic is characterized by a "Dark Mode" first approach, utilizing a heavy architectural structure and expansive whitespace (negative space) to create a sense of scale and prestige. It avoids the soft curves of consumer apps in favor of a more rigid, gallery-like experience.

## Colors
The palette is strictly monochromatic, leveraging deep blacks and high-contrast whites to establish a clear hierarchy. 
- **Primary Background:** Absolute black (#000000) to ensure high-dynamic-range photos pop and OLED screens achieve perfect depth.
- **Surface & Layers:** Dark grays are used sparingly to define interactive surfaces or container boundaries without breaking the dark immersion.
- **Typography:** Pure white for primary headers to ensure maximum legibility, with muted grays for metadata and secondary descriptions to reduce visual noise.

## Typography
The system uses **Inter** for all primary communication to maintain a neutral, systematic, and professional tone. For technical metadata (ISO, Shutter Speed, Aperture), **JetBrains Mono** is introduced to provide a subtle "technical/utilitarian" contrast that reinforces the professional gear aspect of photography.

Tight letter-spacing is applied to large display headers to create a "block" feel, while body text maintains standard tracking for optimal readability. All labels use uppercase styling with slight tracking to differentiate them from prose.

## Layout & Spacing
This design system utilizes a **fluid grid** with significant horizontal margins to create a "gallery wall" effect. 

- **Mobile:** A single-column flow with 20px (1.25rem) side margins. Image grids collapse to 1 or 2 columns maximum.
- **Desktop:** A 12-column grid with 64px (4rem) side margins. The `section-gap` is intentionally large (128px+) to force the user to focus on one project or image at a time.
- **Vertical Rhythm:** Spacing between images in a grid should be minimal (8px - 16px) to keep series related, while spacing between different projects should be expansive.

## Elevation & Depth
Depth is communicated through **tonal layers** and **low-contrast outlines** rather than shadows. 

1. **Base Layer (0):** Pure black background.
2. **Elevated Surface (1):** Deep gray (#0A0A0A) for cards or navigation bars.
3. **Outlines:** 1px solid borders (#262626) are used to define boundaries on interactive elements.

Shadows are entirely omitted to maintain the flat, architectural rigor of the system. Hover states are signaled by opacity shifts (e.g., an image moving from 80% to 100% opacity) or subtle scale transitions rather than elevation changes.

## Shapes
To reinforce the serious and professional atmosphere, this design system uses **Sharp (0px)** corners for all UI elements, including buttons, input fields, and image containers. This "brutalist-lite" approach mimics the physical edges of printed photographs and camera bodies.

## Components
- **Buttons:** Rectangular with 1px white borders. Text is center-aligned, uppercase JetBrains Mono. Hover state: Invert colors (White background, Black text).
- **Image Grids:** Masonry or justified layouts with zero-gap options. On hover, images should reveal a minimal "Label" component showing metadata at the bottom-left.
- **Hero Headers:** Full-bleed imagery with `display-lg` typography overlaid. Use a 40% black scrim to ensure legibility.
- **Input Fields:** Bottom-border only (#262626). Labels float above in `label-sm` style. No rounded corners.
- **Chips/Tags:** Small rectangular boxes with 1px gray borders, used for categorizing shoots (e.g., "EDITORIAL", "PORTRAIT").
- **Navigation:** A minimal top-bar or "hamburger" that reveals a full-screen list of links in `display-lg` typography.