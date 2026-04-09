# Design System — Focus Pouch

## Product Context
- **What this is:** Nootropic pouches (L-theanine, Alpha-GPC, B vitamins, paraxanthine) positioned as a functional replacement for Zyn
- **Who it's for:** Crypto traders, founders, finance professionals who use nicotine pouches and want a healthier performance alternative
- **Space/industry:** Nootropic/functional CPG, nicotine pouch alternatives
- **Project type:** DTC product site + performance media brand (newsletter, content)

## Aesthetic Direction
- **Direction:** Industrial/Utilitarian with Editorial bones
- **Decoration level:** Intentional — subtle grain textures, occasional grid overlays, the visual language of trading terminals and data dashboards
- **Mood:** Precision performance. Dark, sharp, functional. "Bloomberg terminal meets premium streetwear." NOT wellness, NOT clinical. This is a tool, not a treat.
- **Signature element:** Monospace type accents throughout (can labels, headers, data points, prices). This is the "trader terminal" texture that connects the media brand to the product.

## Typography
- **Display/Hero:** Satoshi (900, 700) — geometric, confident, modern. Sharp without being trendy. Loaded from Fontshare.
- **Body:** Geist Sans (400, 500) — clean, slightly technical feel, excellent readability. Loaded from jsdelivr CDN.
- **UI/Labels:** Same as body (Geist Sans 500)
- **Data/Tables:** Geist Mono (400, 700) — tabular-nums, trader-terminal vibe. The signature texture of the brand.
- **Code:** Geist Mono
- **Loading:**
  - Satoshi: `https://api.fontshare.com/v2/css?f[]=satoshi@400,500,700,900&display=swap`
  - Geist: `https://cdn.jsdelivr.net/npm/geist@1.3.1/dist/fonts/geist-sans/style.min.css`
  - Geist Mono: `https://cdn.jsdelivr.net/npm/geist@1.3.1/dist/fonts/geist-mono/style.min.css`
- **Scale:**
  - 2xs: 11px — fine print, legal
  - xs: 12px — monospace labels, nav links, tags
  - sm: 14px — body small, ingredient descriptions, card text
  - base: 16px — body text
  - md: 18px — card titles, ingredient names
  - lg: 20px — subtitles
  - xl: 28px — section emphasis, prices
  - 2xl: 36px — section titles, newsletter headers
  - 3xl: 40px — section titles (large)
  - hero: clamp(48px, 7vw, 88px) — hero headlines only

## Color

### Dark Mode (Default)
- **Approach:** Restrained + one sharp accent
- **Background:** #0A0A0F — near-black with blue shift
- **Surface:** #16161F — elevated panels, cards, ingredients
- **Surface Hover:** #1E1E2A
- **Border:** #2A2A38
- **Text:** #E8E8ED — warm white
- **Text Muted:** #6B6B7B
- **Accent:** #00E5C3 — electric teal. Signals "neural activation." Used for CTAs, highlights, active states, the logo.
- **Accent Dim:** rgba(0, 229, 195, 0.12) — accent backgrounds (tags, badges)
- **Secondary:** #FFB800 — amber/gold. Signals "premium," "winning." Used for prices, subscription badges, secondary emphasis.
- **Secondary Dim:** rgba(255, 184, 0, 0.12)
- **Semantic:**
  - Success: #00CC88
  - Warning: #FFB800 (same as secondary)
  - Error: #FF4444
  - Info: #3B82F6

### Light Mode
- **Background:** #F5F5F0
- **Surface:** #FFFFFF
- **Surface Hover:** #EEEEEA
- **Border:** #D4D4CC
- **Text:** #0A0A0F
- **Text Muted:** #6B6B7B
- **Accent:** #00B89C — slightly desaturated teal for readability on light backgrounds
- **Secondary:** #D49800 — slightly desaturated gold

### Dark Mode Strategy
Dark is the default. Light mode reduces accent saturation by ~10-20% for comfortable reading. Surface colors shift to white/warm gray. The system uses CSS custom properties on `:root` and `:root[data-theme="light"]`.

## Spacing
- **Base unit:** 4px
- **Density:** Comfortable — premium needs breathing room
- **Scale:**
  - 2xs: 2px
  - xs: 4px
  - sm: 8px
  - md: 16px
  - lg: 24px
  - xl: 32px
  - 2xl: 48px
  - 3xl: 64px
  - section: 80px (vertical section padding)
  - hero: 120px (hero top padding)

## Layout
- **Approach:** Grid-disciplined for DTC/product pages, editorial touches for media brand content (asymmetric hero sections, pull quotes)
- **Grid:** 12 columns on desktop, 6 on tablet, 4 on mobile
- **Max content width:** 1200px
- **Container padding:** 24px
- **Border radius:** Deliberately sharp throughout
  - sm: 2px (buttons, inputs, tags)
  - md: 4px (cards, panels)
  - lg: 6px (modals, large containers)
  - full: 9999px (only for avatars/pills if absolutely needed)
- **Signature layout pattern:** 1px-gap grids (ingredients, stats) — the gap becomes a visible border grid, reinforcing the industrial/data aesthetic

## Motion
- **Approach:** Minimal-functional — fast and sharp, no bouncy animations
- **Easing:**
  - Enter: ease-out
  - Exit: ease-in
  - Move: ease-in-out
- **Duration:**
  - Micro: 50-100ms (hover states, border color changes)
  - Short: 150ms (button state transitions, input focus)
  - Medium: 250ms (card hover, panel transitions)
  - Long: 400ms (page transitions only)
- **Rules:** No bounce. No overshoot. No decorative animation. Every motion serves comprehension or responsiveness.

## Brand Voice in UI
- Section labels use monospace, ALL CAPS, with `//` prefix: `// Formulation`, `// Join the Community`
- Product tags use monospace in bordered chips: `15 pouches`, `Nicotine-free`
- The logo is monospace with underscore: `Focus_Pouch`
- Price display uses monospace + amber/gold color
- Data/stats use monospace with teal accent color

## Anti-Patterns (Never Do This)
- No rounded/bubbly shapes (this isn't a wellness brand)
- No green color palette (screams "health food")
- No purple gradients (AI slop)
- No stock photography of people meditating or doing yoga
- No soft/organic textures
- No centered-everything layouts with uniform spacing
- No gradient buttons
- No decorative blobs or abstract shapes

## Decisions Log
| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-04-08 | Initial design system created | Created by /design-consultation based on office-hours product context |
| 2026-04-08 | Dark mode as default | Target demo (crypto/finance/founders) lives in dark interfaces |
| 2026-04-08 | Electric teal (#00E5C3) as primary accent | Differentiates from green (health) and blue (clinical) competitors. "Neural activation" energy. |
| 2026-04-08 | Monospace accents as brand signature | Connects media brand to product. "Trader terminal" texture that no competitor uses. |
| 2026-04-08 | Sharp corners, no border-radius > 6px | Deliberate departure from wellness brand soft shapes. "Tool, not treat." |
| 2026-04-08 | Satoshi + Geist + Geist Mono type stack | Geometric display + technical body + monospace data. Three fonts, one coherent system. |
