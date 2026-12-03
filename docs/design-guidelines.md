# Design Guidelines — JSystems brand

Extracted from https://jsystems.pl/ on 2026-12-03 with the `create-design-system` skill (Playwright CLI, computed styles of the visible page after declining non-essential cookies). The machine-readable source of truth is [`assets/design-tokens.json`](../assets/design-tokens.json).

> **Rights notice:** the JSystems logo and favicon are brand assets of JSystems. Verify usage rights before using or redistributing them outside this course project.

## Assets

| File | Description |
|---|---|
| [`../assets/homepage.png`](../assets/homepage.png) | Full-page reference screenshot (no overlays) |
| [`../assets/logo.svg`](../assets/logo.svg) | Colored wordmark (`/static/images/logo-colored.svg`): gray `#656263` text, red `#ED1C24` accent |
| [`../assets/favicon.png`](../assets/favicon.png) | Favicon: ring of red and gray dots |
| [`../assets/design-tokens.json`](../assets/design-tokens.json) | Design tokens |

## Colors

### Brand

| Token | Hex | Usage |
|---|---|---|
| `brand.primary` | `#800000` | Main brand maroon: primary buttons, search button, active nav link ("Kontakt"), footer column headings, contact band |
| `brand.primaryBright` | `#A00000` | Gradient highlight in CTAs and hero motto |
| `brand.primaryDeep` | `#8B0000` | Gradient ends in large CTAs |
| `brand.logoRed` | `#ED1C24` | Logo accent only |
| `brand.logoGray` | `#656263` | Logo wordmark only |
| `brand.accent` | `#006EE9` | Secondary blue CTA ("Szkolenia dedykowane…") and info chips on `rgba(0,110,233,.1)` |
| `brand.success` | `#2E7D32` | "Gwarantowany" badge text on `#E8F5E9` |
| `brand.successLight` | `#8FD694` | Success text on dark backgrounds |
| `brand.error` / `text.price` | `#FF7A7A` | Prices and alerts on dark backgrounds |

### Backgrounds

| Token | Value | Usage |
|---|---|---|
| `background.default` | `#FFFFFF` | Light sections, cards, inputs |
| `background.light` | `#DEDEDE` | Opinions section |
| `background.dark` | `#0D1117` | Hero and tile sections |
| `background.darker` | `#0B0F1A` | "Najbliższe terminy" and course-grid sections |
| `background.darkSurface` | `#111827` | Rows and panels on dark |
| `background.glass` | `rgba(255,255,255,.04)` + border `rgba(255,255,255,.08)` | Cards on dark |
| `background.topBar` | `rgba(128,0,0,.92)` | Promo top bar |
| `background.overlay` | `rgba(0,0,0,.45)` | Modal backdrop |

### Text

| Token | Value | Usage |
|---|---|---|
| `text.primary` | `#000000` | Body and nav on light |
| `text.heading` | `#1A1A1A` | Section headings on light |
| `text.secondary` / `muted` | `#555555` / `#888888` | Secondary copy, meta |
| `text.onDark` | `#FFFFFF` | Text on dark and maroon |
| `text.onDarkHeading` | `#F0F0F0` | Section headings on dark |
| `text.onDarkSecondary` | `rgba(255,255,255,.85)` | Body on dark |
| `text.onDarkMuted` | `rgba(255,255,255,.5)` | Meta on dark |

## Typography

- **Family:** `Poppins, "Poppins Fallback", Arial, sans-serif`. It is used for all text on the site.
- **Source:** Google Fonts, not self-hosted, so no font files were downloaded. Load it with:
  `https://fonts.googleapis.com/css2?family=Poppins:ital,wght@0,400;0,500;0,700;0,800;1,400;1,700&display=swap`
- The site defines a metric-matched `"Poppins Fallback"` `@font-face` on local Arial (`size-adjust: 108.6%` for regular, `103.83%` for bold) to limit layout shift.
- **Icons:** Font Awesome 6 Free, self-hosted by the site as an icon library. It is not a brand typeface and was not downloaded.

| Weight | Value | Usage |
|---|---|---|
| regular | 400 | Body, subtitles |
| medium | 500 | Inputs, secondary nav |
| semibold | 600 | White and outline buttons |
| bold | 700 | Nav, card titles, most UI labels (most common weight) |
| extrabold | 800 | Section headings, hero motto, prices, big CTAs |

| Size token | Value | Usage |
|---|---|---|
| xs | 11px | Badges ("HOT"), fine meta |
| sm | 14px | Inputs, badges |
| base | 16px | Body |
| md | 18px | Nav links, card titles (h3) |
| lg | 20px | Primary button text |
| xl | 22px | Large gradient CTA, small h2 |
| 2xl | 25.6px | Hero motto (uppercase, `letter-spacing: 4px`) |
| 3xl | 32px | Section heading on dark |
| 4xl | 36px | Section heading on light |

Line height is 1.25–1.3 for headings and `normal` for body text.

## Spacing

The site has no strict scale. Values cluster on a **4px base**, with generous horizontal padding on pill buttons: 4, 8, 12, 16, 20, 24, 28, 32, 40, 50 and 60px. Header padding is `20px 50px`; top bar padding is `11px 24px`.

## Border radius

| Token | Value | Usage |
|---|---|---|
| sm | 6px | Small controls |
| md | 8px | Textarea, search field corners |
| lg | 12px | Course cards on dark |
| xl | 16px | White cards, hero container corners |
| badge | 20px | Status badges |
| full | 50px | **All buttons and the hero motto pill** (most common radius) |
| circle | 50% | Icon buttons, carousel arrows, avatars |

## Shadows

| Token | Value | Usage |
|---|---|---|
| card | `0 8px 32px rgba(0,0,0,.12)` | Light cards |
| raised | `0 4px 20px rgba(0,0,0,.2)` | Raised items on dark |
| brandGlow | `0 4px 25px rgba(128,0,0,.3)` | Primary maroon button |
| brandGlowStrong | `0 6px 28px rgba(128,0,0,.48)` | Large gradient CTA |

## Components

- **Top bar:** full-width maroon strip (`rgba(128,0,0,.92)`), white 17px text, promo on the left and phone and email on the right with round translucent icon chips.
- **Header:** a rounded container (16px+) over a gray tech image. It holds the white (inverted) logo on the left, a pill search input, and bold 18px black nav links with `→` arrows. "Kontakt" is maroon. A "HOT" maroon mini-badge sits next to "Szkolenia z AI".
- **Hero motto:** uppercase pill with a maroon gradient, a white 1px translucent border, 800 weight and 4px letter-spacing.
- **Search:** white input with a maroon magnifier icon and a solid maroon "Szukaj" button attached on the right.
- **Buttons** (all pill, 50px radius):
  - *Primary:* `#800000` background, white bold text, `padding: 14px 50px`, maroon glow.
  - *Primary gradient (hero CTA):* `linear-gradient(135deg,#8B0000,#A00000,#8B0000)`, 22px/800, `padding: 22px 60px`.
  - *White:* white background, maroon text, 17px/600. Used on dark or maroon tiles ("Przejdź").
  - *Outline on dark:* transparent background, 1px white border, white text. Used in the footer contact band.
  - *Secondary blue:* `#006EE9` pill for "Szkolenia dedykowane".
- **Course rows (dark list):** `#111827` panels showing title, trainer avatar, date chips, a green "Gwarantowany" badge, a `#FF7A7A` price in 800 weight, and a maroon "Sprawdź" button.
- **Course cards (dark grid):** glass cards (`rgba(255,255,255,.04)`, 1px `rgba(255,255,255,.08)`, 12px radius) with an image on top and the title and meta below.
- **Badges:** success badge with `#E8F5E9` background, `#2E7D32` text, 20px radius, 14px/700.
- **Inputs and textarea:** white, 8px radius, `14px 18px` padding, 16px text.
- **Footer:** a maroon contact band with a white 34px/800 heading, large phone numbers (28px/800) and an outline button. Below it are a contact form and multi-column link lists with maroon column headings.

## Logo usage

- `assets/logo.svg` is the **colored** wordmark (gray text with a red dot accent). Use it on white or light backgrounds.
- On dark, image or maroon backgrounds, the site displays the **same file inverted to white** with CSS `filter: brightness(0) invert(1)`. Do this rather than creating a separate file.
- The rendered header size is about 207px wide. Keep the aspect ratio of 230×72, and do not recolor the red accent on light backgrounds.
- The favicon (`assets/favicon.png`) is the dot-ring symbol. You can use it as an app icon or avatar.

## Visual style summary

JSystems presents itself as a confident, professional IT training brand. Deep maroon (`#800000`) is the single dominant accent against near-black tech sections (`#0B0F1A`/`#0D1117`) and clean white content areas. Typography is all Poppins, mostly bold and extra-bold, which makes headings and CTAs feel energetic and assertive. Shapes are soft: pill buttons everywhere, 12–16px card corners and diffuse shadows, with maroon glows on key actions. Green "guaranteed" badges and red prices add trust and urgency without leaving the restrained red-black-white palette.
