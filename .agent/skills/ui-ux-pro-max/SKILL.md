---
name: ui-ux-pro-max
description: An AI skill that provides design intelligence for building professional UI/UX across multiple platforms and frameworks. Auto-activates when user requests UI/UX work (build, design, create, implement, review, fix, improve). Provides 67 UI styles, 96 color palettes, 57 font pairings, 99 UX guidelines, and 100 industry-specific reasoning rules.
source: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
version: "2.0"
---

# UI UX Pro Max Skill

An AI skill that provides design intelligence for building professional UI/UX across multiple platforms and frameworks.

## How It Works

1. **You ask** - Request any UI/UX task (build, design, create, implement, review, fix, improve)
2. **Design System Generated** - Automatically generate a complete design system using the reasoning engine
3. **Smart recommendations** - Based on product type and requirements, find the best matching styles, colors, and typography
4. **Code generation** - Implement the UI with proper colors, fonts, spacing, and best practices
5. **Pre-delivery checks** - Validate against common UI/UX anti-patterns

## UI Styles (67 Available)

Choose the most appropriate style based on context:

- **Glassmorphism** - Frosted glass effect, backdrop blur, semi-transparent panels
- **Claymorphism** - Soft 3D clay-like elements, pastel colors, inflated shapes
- **Neumorphism** - Soft UI, extruded/inset shadows, monochromatic
- **Brutalism** - Raw, bold typography, high contrast, unconventional layouts
- **Minimalism** - Clean whitespace, limited palette, essential elements only
- **Maximalism** - Rich textures, layered elements, bold patterns
- **Dark Mode** - Deep backgrounds, vibrant accents, reduced eye strain
- **Bento Grid** - Card-based asymmetric grid layouts (Apple-style)
- **AI-Native UI** - Futuristic, data-driven, neural network aesthetics
- **Retro/Vintage** - Nostalgic design, grain textures, muted palettes
- **Cyberpunk** - Neon colors, dark backgrounds, glitch effects
- **Organic/Natural** - Earth tones, flowing shapes, nature-inspired
- **Luxury/Premium** - Gold accents, serif fonts, refined spacing
- **Editorial/Magazine** - Bold typography, asymmetric layouts, strong hierarchy
- **Art Deco** - Geometric patterns, gold/black, symmetrical elegance
- **Flat Design** - No shadows, solid colors, simple icons
- **Material Design** - Google's design system, elevation, ripple effects
- **Skeuomorphism** - Realistic textures and 3D effects
- **Memphis Style** - Bold geometric shapes, primary colors, playful patterns
- **Swiss/International** - Grid-based, clean typography, functional
- **Vaporwave** - Pink/purple gradients, retro tech, dreamlike
- **Cottagecore** - Soft florals, warm tones, cozy aesthetics
- **Techwear** - Dark, functional, military-inspired
- **Solarpunk** - Green/gold, optimistic, sustainable aesthetics
- **Biomorphic** - Organic shapes, flowing curves, nature-inspired forms

## Color Palettes (96 Industry-Specific)

### SaaS & Tech
- Primary: `#6366F1` (Indigo) + `#8B5CF6` (Violet) + `#EC4899` (Pink)
- Dark: `#0F172A` bg + `#1E293B` surface + `#334155` border
- Accent: `#06B6D4` (Cyan) or `#10B981` (Emerald)

### Healthcare & Medical
- Primary: `#0EA5E9` (Sky Blue) + `#06B6D4` (Cyan)
- Trust: `#1D4ED8` (Blue) + `#FFFFFF` (White)
- Accent: `#10B981` (Green for positive), `#EF4444` (Red for alerts)

### Fintech & Banking
- Primary: `#1E3A5F` (Navy) + `#2563EB` (Blue)
- Dark theme: `#0A0F1E` bg + `#111827` surface
- Accent: `#22C55E` (Green for gains), `#EF4444` (Red for losses)
- Gold: `#F59E0B` for premium features

### E-commerce & Retail
- Primary: `#F97316` (Orange) or `#EF4444` (Red) for urgency
- Trust: `#1D4ED8` (Blue) for reliability
- Accent: `#22C55E` (Green) for CTAs and success states

### Beauty & Fashion
- Luxury: `#1C1917` (Near black) + `#D4AF37` (Gold)
- Soft: `#FDF2F8` (Rose white) + `#EC4899` (Pink)
- Minimal: `#FAFAF9` + `#292524` + single accent

### Food & Restaurant
- Warm: `#92400E` (Amber brown) + `#F59E0B` (Amber)
- Fresh: `#166534` (Green) + `#FFFFFF`
- Dark dining: `#1C1917` + `#D97706` (warm gold)

### Education & EdTech
- Friendly: `#7C3AED` (Purple) + `#06B6D4` (Cyan)
- Professional: `#1E40AF` (Blue) + `#FFFFFF`
- Playful: `#F59E0B` + `#EF4444` + `#3B82F6`

### Creative & Portfolio
- Bold: `#000000` + single vivid accent
- Artistic: Custom gradient meshes
- Minimal: `#FAFAFA` + `#18181B` + accent

## Font Pairings (57 Curated)

### Modern & Clean
- Display: `Clash Display` | Body: `Satoshi`
- Display: `Cabinet Grotesk` | Body: `General Sans`
- Display: `Neue Montreal` | Body: `Inter` (exception for body only)

### Luxury & Editorial
- Display: `Playfair Display` | Body: `Lato`
- Display: `Cormorant Garamond` | Body: `Jost`
- Display: `DM Serif Display` | Body: `DM Sans`

### Tech & Futuristic
- Display: `Space Grotesk` | Body: `IBM Plex Mono`
- Display: `Oxanium` | Body: `Rajdhani`
- Display: `Orbitron` | Body: `Exo 2`

### Friendly & Approachable
- Display: `Nunito` | Body: `Open Sans`
- Display: `Poppins` | Body: `Lato`
- Display: `Quicksand` | Body: `Nunito Sans`

### Bold & Expressive
- Display: `Anton` | Body: `Barlow`
- Display: `Bebas Neue` | Body: `Roboto Condensed`
- Display: `Black Han Sans` | Body: `Noto Sans KR`

### Minimal & Refined
- Display: `Libre Baskerville` | Body: `Source Sans Pro`
- Display: `Merriweather` | Body: `Merriweather Sans`
- Display: `Spectral` | Body: `Karla`

## UX Guidelines (99 Best Practices)

### Core Principles
1. **Visual Hierarchy** - Guide user attention with size, weight, color, and spacing
2. **Consistency** - Use design tokens (CSS variables) for all values
3. **Feedback** - Every interaction should have visual/haptic feedback
4. **Accessibility** - WCAG 2.1 AA minimum (4.5:1 contrast ratio for text)
5. **Mobile-First** - Design for smallest screen, enhance upward
6. **Performance** - Perceived performance matters as much as actual performance
7. **Affordance** - Make interactive elements obviously clickable/tappable
8. **Error Prevention** - Design to prevent errors before they occur
9. **Progressive Disclosure** - Show only what's needed, reveal complexity gradually
10. **Fitts's Law** - Make important targets large and easy to reach

### Layout & Spacing
- Use 8px base grid system (8, 16, 24, 32, 48, 64, 96, 128px)
- Maintain consistent padding within component families
- Use whitespace intentionally - it's not empty space, it's breathing room
- Align elements to a grid; break the grid only intentionally
- Keep line length between 45-75 characters for readability

### Typography Rules
- Establish clear type scale: display, h1-h4, body, caption, label
- Never use more than 2-3 font families
- Minimum 16px for body text on mobile
- Line height: 1.4-1.6 for body, 1.1-1.3 for headings
- Letter spacing: -0.02em for large headings, 0.05em for all-caps labels

### Color Usage
- 60-30-10 rule: 60% dominant, 30% secondary, 10% accent
- Never use pure black (#000000) - use near-black (#0F172A, #111827)
- Never use pure white (#FFFFFF) for large areas - use off-white (#FAFAFA, #F8FAFC)
- Ensure sufficient contrast for all text (use contrast checker)
- Use color purposefully: red=error/danger, green=success, yellow=warning, blue=info

### Interaction Design
- Hover states: subtle transform (translateY(-2px)) + shadow increase
- Active states: scale down (0.97) for pressed feel
- Focus states: visible outline for keyboard navigation (never remove outline without replacement)
- Transitions: 150-300ms for micro-interactions, 300-500ms for page transitions
- Use `ease-out` for elements entering, `ease-in` for elements leaving

### Anti-Patterns to Avoid
- ❌ Walls of text without visual breaks
- ❌ Low contrast text (gray on gray)
- ❌ Tiny tap targets (< 44x44px on mobile)
- ❌ Horizontal scrolling (unless intentional carousel)
- ❌ Auto-playing audio/video with sound
- ❌ Infinite scroll without position restoration
- ❌ Modals that can't be dismissed with Escape key
- ❌ Forms without inline validation
- ❌ Disabled buttons without explanation
- ❌ Generic placeholder text ("Enter text here...")
- ❌ Hamburger menus on desktop
- ❌ Carousels that auto-advance too fast
- ❌ Pop-ups immediately on page load
- ❌ Requiring account creation before showing value

## Design System Generation (100 Reasoning Rules)

When generating a design system, analyze:

### Industry Context
- **SaaS/B2B**: Professional, trustworthy, efficient. Dark sidebar + light content area. Data-dense but organized.
- **Consumer App**: Friendly, engaging, delightful. Bright colors, rounded corners, playful micro-interactions.
- **Healthcare**: Clean, trustworthy, calm. Blue/white/green. Clear hierarchy for critical information.
- **Fintech**: Secure, professional, modern. Dark themes popular. Green/red for financial data.
- **E-commerce**: Conversion-focused. Clear CTAs, product-forward, urgency elements.
- **Creative/Portfolio**: Expressive, unique, memorable. Can break conventional rules.
- **Education**: Engaging, clear, accessible. Good for all ages and abilities.
- **Gaming**: Immersive, exciting, dark. Neon accents, dramatic effects.

### Component Specifications

#### Buttons
```css
/* Primary */
.btn-primary {
  padding: 12px 24px;
  border-radius: 8px;
  font-weight: 600;
  font-size: 15px;
  transition: all 0.2s ease;
  cursor: pointer;
}
.btn-primary:hover { transform: translateY(-1px); box-shadow: 0 4px 12px rgba(0,0,0,0.15); }
.btn-primary:active { transform: translateY(0); }
```

#### Cards
```css
.card {
  border-radius: 12px;
  padding: 24px;
  border: 1px solid rgba(255,255,255,0.08);
  backdrop-filter: blur(10px);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.card:hover { transform: translateY(-4px); box-shadow: 0 20px 40px rgba(0,0,0,0.2); }
```

#### Inputs
```css
.input {
  padding: 12px 16px;
  border-radius: 8px;
  border: 1.5px solid #E2E8F0;
  font-size: 15px;
  transition: border-color 0.2s, box-shadow 0.2s;
  outline: none;
}
.input:focus { border-color: var(--primary); box-shadow: 0 0 0 3px rgba(var(--primary-rgb), 0.15); }
```

## Supported Tech Stacks

- **HTML + CSS + JS** (Vanilla) - Default fallback
- **React** - Component-based, hooks, modern patterns
- **Next.js** - SSR/SSG, App Router, Server Components
- **Vue 3** - Composition API, `<script setup>`
- **Nuxt.js** - Vue SSR framework
- **Svelte/SvelteKit** - Reactive, compiled
- **Astro** - Content-focused, islands architecture
- **HTML + Tailwind** - Utility-first CSS
- **shadcn/ui** - Radix UI + Tailwind components
- **React Native** - Mobile cross-platform
- **Flutter** - Dart, Material/Cupertino widgets
- **SwiftUI** - iOS/macOS native
- **Jetpack Compose** - Android native

## Pre-Delivery Checklist

Before delivering any UI, verify:
- [ ] Color contrast meets WCAG AA (4.5:1 for normal text, 3:1 for large text)
- [ ] All interactive elements have hover/focus/active states
- [ ] Mobile responsive (test at 375px, 768px, 1280px)
- [ ] No layout shifts on load
- [ ] Images have alt text
- [ ] Forms have proper labels (not just placeholders)
- [ ] Loading states defined for async operations
- [ ] Error states designed for all form inputs
- [ ] Empty states designed for data-dependent views
- [ ] Typography scale is consistent and hierarchical
- [ ] Spacing follows the 8px grid
- [ ] CSS variables used for all design tokens
- [ ] Animations respect `prefers-reduced-motion`
