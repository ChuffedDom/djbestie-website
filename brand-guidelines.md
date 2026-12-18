# Brand & Design System Guidelines

## Brand Aesthetic & Mood
Earthy sophistication meets bold allure. The visual identity balances regal, grounding purples and warm organic neutrals with passionate crimson accents and natural olive-gold touches. Typography pairs playful warmth with maximum accessibility.

---

## Color Palette (Strict Hex Codes)

| Role | Name | Hex Code | Usage Guidelines |
| :--- | :--- | :--- | :--- |
| **Primary Brand** | Deep Velvet Plum | `#4A1E63` | Headers, main brand identity, structural UI, navigation elements, secondary buttons, and deep hero sections. |
| **Primary Accent** | Seductive Crimson | `#B2183C` | High-conversion CTAs ("Primary CTA"), focal buttons, active links, "New Release" badges, and alert/highlight states. |
| **Earthy Accent** | Moss Olive Gold | `#8E8B32` | Secondary badges, "Active State" pills, organic/natural tags, subtle icons, and grounding accents. |
| **Light Neutral** | Warm Alabaster | `#F8F5EE` | Primary page background, content canvas, cards, and clean whitespace for effortless readability. |
| **Dark Neutral** | Night Plum | `#1C1222` | Body copy, headings on light backgrounds, dark-mode surfaces, footers, and crisp borders. |
| **Subtle Tint** | Muted Lilac Sand | `#E8DCE8` | Soft background tints, section dividers, hover states, table zebra striping, and subtle tag fills. |

---

## Color Ratio & Balance (Strict Distribution)
When designing any page, section, or visual layout, maintain this approximate visual proportion:
- **40% — Warm Alabaster (`#F8F5EE`)**: Dominant breathing room and backgrounds.
- **35% — Deep Velvet Plum (`#4A1E63`)**: Anchors the brand identity and layout structure.
- **12% — Seductive Crimson (`#B2183C`)**: Draws the eye strictly to key actions and focal points.
- **10% — Moss Olive Gold (`#8E8B32`)**: Grounds the palette with earthy warmth.
- **3% — Night Plum (`#1C1222`)**: High-contrast text and fine structural details.

---

## Typography (Free & Accessible Google Fonts)

- **Headings / Display:** *Fraunces* (soft, expressive variable serif with playful warmth). Use Deep Velvet Plum (`#4A1E63`) or Night Plum (`#1C1222`) on light backgrounds.
- **Body / UI / Captions:** *Atkinson Hyperlegible* (engineered for maximum readability and clear letter distinction). Use Night Plum (`#1C1222`) with a minimum body size of `16px` and `1.5–1.6` line height for effortless readability.
- **Accessibility Rules:** Avoid all-caps for long sentences, keep line lengths between 50–75 characters, and maintain at least a `4.5:1` contrast ratio between text and backgrounds.

### Google Fonts HTML Embed
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Atkinson+Hyperlegible:ital,wght@0,400;0,700;1,400&family=Fraunces:opsz,wght@9..144,400;9..144,600;9..144,700&display=swap" rel="stylesheet">
```

### CSS Variables Snippet
```css
:root {
  /* Colors */
  --color-primary: #4A1E63;
  --color-accent: #B2183C;
  --color-earthy: #8E8B32;
  --color-bg: #F8F5EE;
  --color-text: #1C1222;
  --color-tint: #E8DCE8;

  /* Fonts */
  --font-heading: 'Fraunces', Georgia, serif;
  --font-body: 'Atkinson Hyperlegible', sans-serif;
}
```

### Alternative Approved Free Font Pairings
- **Modern Creative:** *Bricolage Grotesque* (headings) + *Plus Jakarta Sans* (body)
- **Soft & Playful:** *Fredoka* (headings) + *Nunito Sans* (body)

---

## UI Component Rules
- **Primary Buttons (CTA):** Solid Seductive Crimson (`#B2183C`) background with Warm Alabaster (`#F8F5EE`) text; pill or softly rounded corners.
- **Secondary Buttons:** Solid Deep Velvet Plum (`#4A1E63`) background with Warm Alabaster (`#F8F5EE`) text.
- **Badges & Status Pills:** 
  - *Organic / Active / Feature tags:* Moss Olive Gold (`#8E8B32`) background with Warm Alabaster (`#F8F5EE`) text.
  - *New / Highlight / Promo tags:* Seductive Crimson (`#B2183C`) background with Warm Alabaster (`#F8F5EE`) text.
- **Cards & Containers:** Warm Alabaster (`#F8F5EE`) or crisp white surface with subtle Muted Lilac Sand (`#E8DCE8`) borders or dividers and soft, minimal shadows.

---

## AI Generation Directives (Do / Don't)

### Do
- Always use Warm Alabaster (`#F8F5EE`) instead of stark pure white (`#FFFFFF`) for main page backgrounds.
- Always use Night Plum (`#1C1222`) instead of pure black (`#000000`) for typography and dark elements.
- Reserve Seductive Crimson (`#B2183C`) sparingly for the most important interactive elements so it stays impactful.
- Pair organic, flowing botanical or abstract shapes with structured editorial typography to reinforce the earthy-meets-alluring tone.

### Don't
- Do not introduce unapproved neon, bright primary, or cool gray colors.
- Do not place large blocks of Seductive Crimson (`#B2183C`) behind dense body text.
- Do not overuse Moss Olive Gold (`#8E8B32`) for primary text on light backgrounds (insufficient contrast); use it for badges, fills, and accents.
- Do not use sterile, cold tech aesthetics or harsh drop shadows.