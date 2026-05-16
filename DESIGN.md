---
name: Professional Fintech Hub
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
  on-surface-variant: '#434654'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#737686'
  outline-variant: '#c3c5d7'
  surface-tint: '#1353d8'
  primary: '#003fb1'
  on-primary: '#ffffff'
  primary-container: '#1a56db'
  on-primary-container: '#d4dcff'
  inverse-primary: '#b5c4ff'
  secondary: '#555f6d'
  on-secondary: '#ffffff'
  secondary-container: '#d6e0f1'
  on-secondary-container: '#596372'
  tertiary: '#005439'
  on-tertiary: '#ffffff'
  tertiary-container: '#006f4d'
  on-tertiary-container: '#7ff2be'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b5c4ff'
  on-primary-fixed: '#00174d'
  on-primary-fixed-variant: '#003dab'
  secondary-fixed: '#d9e3f4'
  secondary-fixed-dim: '#bdc7d8'
  on-secondary-fixed: '#121c28'
  on-secondary-fixed-variant: '#3e4755'
  tertiary-fixed: '#85f8c4'
  tertiary-fixed-dim: '#68dba9'
  on-tertiary-fixed: '#002114'
  on-tertiary-fixed-variant: '#005137'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
  status-error: '#DC2626'
  status-success: '#059669'
  glass-stroke: rgba(255, 255, 255, 0.4)
  glass-fill: rgba(255, 255, 255, 0.7)
typography:
  display-hero:
    fontFamily: Manrope
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Manrope
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-md:
    fontFamily: Manrope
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
  label-status:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
  legal-disclaimer:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 18px
    letterSpacing: 0.01em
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
  xl: 48px
  container-max: 1280px
  gutter: 20px
---

## Brand & Style

The design system is engineered to project **reliability, transparency, and technical proficiency**. As an independent service point for banking, the UI must balance the institutional gravity of traditional finance with the speed and accessibility of modern fintech.

The primary design style is **Corporate Modern with Glassmorphic accents**. This approach uses high-quality typography and structured grids to establish authority, while leveraging translucent layers and subtle background blurs to create a sense of depth and lightness. The interface should feel like a premium tool—precise, fast, and secure.

Key visual principles:
- **Clarity over Decoration:** Every element serves a functional purpose, particularly the real-time status indicators.
- **Trust via Precision:** Sharp alignment, consistent spacing, and refined transitions demonstrate attention to detail.
- **Accessible Professionalism:** A welcoming yet serious aesthetic that accommodates both high-frequency agents and everyday banking customers.

## Colors

The palette is anchored by **Trust Blue (#1A56DB)**, a deep, authoritative blue that signals stability. **Professional Gray (#4B5563)** provides a neutral foundation for text and UI architecture, ensuring high legibility without the harshness of pure black.

**Success Green (#059669)** and a complementary **Status Red (#DC2626)** are reserved strictly for functional feedback—indicating system availability, transaction success, or service outages. 

The background utilizes a **Clean White** and near-white neutral (#F9FAFB) to facilitate the glassmorphic layers. Glass elements should use a semi-transparent white fill with a subtle white stroke to define boundaries against the light background.

## Typography

This design system uses a multi-font approach to maximize readability and functional hierarchy:
- **Manrope** is used for headlines. Its modern, geometric construction feels contemporary and professional.
- **Inter** is the workhorse for body content and checklists, chosen for its exceptional legibility at small sizes.
- **JetBrains Mono** is utilized for status labels and "Live Tickers." The monospaced nature emphasizes the "data-driven" and "real-time" aspect of the service.

**Mandatory Disclaimer Styling:** The disclaimer must be styled using the `legal-disclaimer` token. It should be presented in a subtle gray container at the footer or below the hero section, ensuring it is legible but visually secondary to the primary banking actions.

## Layout & Spacing

The system follows a **12-column fluid grid** for desktop and a **single-column fluid layout** for mobile, optimized for PWA performance. 

- **Spacing Rhythm:** Based on a 4px baseline. Most component gaps should use `md` (16px) or `lg` (24px) to maintain a "Clean White" aesthetic with ample whitespace.
- **Mobile First:** As a service point tool, the layout must prioritize touch targets. Margins on mobile are set to 16px to maximize screen real estate for service cards.
- **Content Reflow:** Detailed service cards should stack vertically on mobile and transition to a 2 or 3-column grid on tablet/desktop.

## Elevation & Depth

Hierarchy is achieved through **Tonal Layering and Glassmorphism** rather than traditional heavy shadows.

- **Level 0 (Base):** Clean White surface.
- **Level 1 (Cards):** Subtle 1px border (#E5E7EB) with a very soft, high-diffusion shadow (0px 4px 20px rgba(0,0,0,0.03)).
- **Level 2 (Glass Overlays/Modals):** Backdrop-blur (12px) with a semi-transparent white fill. This is used for navigation bars and status tickers that stay pinned during scroll.
- **Interactive Depth:** On hover, buttons and cards should slightly "lift" using a more pronounced but still tinted shadow (rgba(26, 86, 219, 0.1)).

## Shapes

The shape language is **Rounded (0.5rem / 8px)**. This radius is applied to all primary UI elements including service cards, input fields, and buttons. 

- **Pill Shapes:** Reserved exclusively for status indicators (e.g., "Online", "Available") to distinguish them from actionable buttons.
- **Standard Radius:** 8px for most containers creates a friendly but structured feel.
- **Large Radius:** 16px (rounded-lg) may be used for featured hero sections or primary service containers to soften the overall visual weight.

## Components

### Buttons
- **Primary:** Trust Blue background, White text. High-contrast, 8px radius.
- **Secondary:** White background with Trust Blue border and text.
- **Transitions:** All buttons must feature a 200ms ease-in-out transition on hover (subtle scale-up 1.02x or background color shift).

### Service Cards
Detailed cards for document checklists should use a white background, 1px gray stroke, and clear typography. Use icons for different banking services (AEPS, Account Opening) to aid quick scanning.

### Status Indicators
- **Available:** Success Green pill with a pulsing 2px outer glow to indicate "Live" status.
- **Unavailable:** Status Red pill, static.
- Use **JetBrains Mono** for the text inside these indicators to give them a "system-status" feel.

### Input Fields
Clean, 1px Professional Gray border. On focus, the border transitions to Trust Blue with a soft blue outer glow (3px).

### Mandatory Disclaimer
A dedicated full-width component with a subtle light-gray background (#F3F4F6). Text must be centered, using the `legal-disclaimer` typography token, clearly stating the independent nature of the CSP.