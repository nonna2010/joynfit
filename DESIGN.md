# JoynFit Design System

**Source:** https://nonna2010.github.io/joynfit/  
**Capture:** Firecrawl scrape `2026-12-10` (Africa/Cairo), formats: branding + full-page screenshot + images + markdown  
**Reference screenshot:** `/opt/cursor/artifacts/joynfit-live-reference.png` (1440×6792)  
**Also inspected:** local logo + product packaging photos in `assets/images/`

---

## Observed (live site)

### Brand
- **Name:** JoynFit
- **Logo:** Circular emblem — dark chocolate wordmark + orange leaping figure + cream disc (`assets/images/brand/joynfit_logo.png`)

### Extracted tokens (Firecrawl branding)
| Role | Value | Evidence |
|------|--------|----------|
| Background | `#FAF8F5` | branding.colors.background |
| Text body | `#574D47` | branding.colors.textPrimary |
| Secondary / ink | `#45270B` | branding.colors.secondary |
| Primary CTA | `#4A6F54` (matcha green) | branding.colors.primary / buttonPrimary |
| Heading font | Playfair Display ~54px H1 | branding.typography |
| Body font | Plus Jakarta Sans ~18px | branding.typography |
| Primary button | Pill `border-radius: 9999px`, green fill, soft green shadow | branding.components.buttonPrimary |
| Inputs | White, `#EDE9E5` border, 18px radius | branding.components.input |
| Spacing base | 4px | branding.spacing.baseUnit |

### Layout patterns (screenshot + HTML)
1. Sticky light nav — logo left, links center, EN/ع + Instagram right  
2. Split hero — copy left, inset rounded product card right with floating badges  
3. Pillar icon cards (4-up)  
4. Product grid with quick-view  
5. WhatsApp order form  
6. Review cards + video + Instagram strip  
7. Dark chocolate footer  

### Gap vs packaging photography
Packaging and logo lead with **chocolate brown + ember orange + marble daylight**. The live UI leans **cream + serif + matcha**, which reads as a generic wellness template more than the physical product.

---

## Rebuild direction (implementation)

**Concept:** Energetic artisan studio — daylight product photography as the hero plane; chocolate type; orange motion accent from the logo figure.

### Proposed tokens (implementation choices)
```css
--cocoa: #2B1810;
--cocoa-soft: #4A2E1F;
--ember: #E86A2C;
--ember-deep: #C4511A;
--marble: #F3F0EB;          /* cooler stone, not flat #F4F1EA cream */
--chalk: #FFFCFA;
--ink: #2B1810;
--muted: #6B5A4E;
--line: rgba(43, 24, 16, 0.12);
--seed: #3F6B4A;            /* secondary only (pumpkin/seed moments) */
--font-display: "Syne", sans-serif;
--font-body: "Figtree", sans-serif;
--font-arabic: "Cairo", sans-serif;
--radius-ctl: 14px;         /* controls — not endless pills */
--radius-media: 0;          /* hero media full-bleed */
```

### Hero rules (this rebuild)
- Full-bleed product photograph as the first viewport plane  
- Brand logo as a hero-level signal (large), then one headline, one sentence, one CTA group  
- No floating badges / promo chips on the hero image  
- No inset hero card, no pill cluster in the first viewport  

### Section jobs
| Section | One job |
|---------|---------|
| Hero | Brand + desire + order CTA |
| About | Philosophy proof (not a card grid of marketing) |
| Products | Browse + quick view (cards OK — interaction) |
| Order | WhatsApp handoff |
| Reviews | Social proof screenshots |
| Video | Watch tasting / community |
| Instagram | Follow |
| Footer | Nav + promise |

### Motion (2–3 intentional)
1. Hero content stagger fade/rise  
2. Slow Ken-Burns drift on hero photo  
3. Product media lift on hover / scroll reveal  

### Stack
Static HTML/CSS/JS — keep existing `cms.js`, `i18n.js`, `landingPage.js` hooks (`data-cms-*`, modal IDs, order form IDs, `.seq-item`, `.product-card`, `.review-card`).

### Unresolved / fidelity notes
- Live CMS may override some copy/media after publish; design tokens above are the visual source of truth for this rebuild.  
- Mobile layout was inferred from CSS breakpoints, not a separate Firecrawl mobile viewport capture.  
- Exact packaging hexes are visual estimates from product JPEGs, not spectrophotometer readings.
