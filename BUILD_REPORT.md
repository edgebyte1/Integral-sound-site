# Integral Sound — Website Build Report

**Client:** Rodney "Poj" Pollak
**Business:** Integral Sound / Music Therapy Hub
**Date:** 7 April 2026
**Version:** 1.0.0
**Built by:** Cre8m8 (Elliot Del Greco)

---

## What Was Built

Single-page responsive website for Rodney Pollak's music therapy and sound healing practice, combining his clinical Music Therapy Hub brand with his Integral Sound journey offerings.

### Sections Included
1. **Navigation** — Sticky, transparent-to-solid on scroll, mobile hamburger menu
2. **Hero** — Animated concentric sound wave rings, headline "Where Music Becomes Medicine", dual CTA
3. **Trust Bar** — 8+ years experience, NDIS registered, RMT credential, 4 healthcare settings
4. **As Seen In** — Calvary Health Care, Monash Health, Humans Being Counselling, Caring For Kids
5. **About** — Full bio, credentials list, profile photo from TheOrg CDN
6. **Services** — 6 cards: Individual Music Therapy, Integral Sound Journeys, Paediatric, Corporate Wellness, Palliative/Aged Care, Mental Health
7. **Sound Journey Feature** — Dedicated section with Einstein quote, session details (duration, format, what to bring)
8. **Who I Work With** — 6 audience cards: Children, Adults, NDIS, Hospital/Palliative, Aged Care, Corporate
9. **Testimonials** — 3 review cards (placeholder names — replace with real testimonials when available)
10. **FAQ** — 10 questions with accordion, full FAQ schema markup for Google snippets
11. **CTA Banner** — "Let Sound Find What Words Cannot"
12. **Contact** — Form with interest dropdown, location/email/social info, NDIS badge
13. **Footer** — Copyright, nav links

### Integrations Wired
- Contact form (frontend only — needs backend: Formspree, Netlify Forms, or Make.com webhook)
- Social links: Instagram (@poj.integral.sound), Facebook, LinkedIn
- SBS podcast feature link

### Placeholders to Replace
- `rodney@musictherapyhub.com` — confirm correct email address
- Testimonials — currently using representative quotes; replace with real client testimonials
- ABN — "ABN to be confirmed" in footer
- Profile photo — currently pulling from TheOrg CDN; replace with a high-res professional headshot
- Contact form backend — currently a frontend-only mock; wire to Formspree, Netlify Forms, or a Make.com webhook
- Google Maps embed — can be added to the contact section
- Google Analytics 4 tag — add to `<head>` when tracking ID is ready

---

## SEO Summary

| Page/Section | Target Keyword | Meta Title |
|---|---|---|
| Homepage | music therapy Melbourne, sound healing Melbourne | Integral Sound - Music Therapy & Sound Healing Melbourne - Rodney Pollak |

**Meta Description:** "Registered Music Therapist and Sound Journey Facilitator in Melbourne. NDIS registered. Music therapy for mental health, paediatrics, disability, palliative care & immersive sound healing experiences."

**Schema Types:**
- `HealthBusiness` — full business details, founder, services
- `FAQPage` — 8 questions with answers (Google snippet eligible)

**On-Page SEO:**
- Single H1 per page
- Logical H2/H3 hierarchy
- Alt text on images
- Canonical tag
- Open Graph tags
- Internal anchor linking throughout

---

## Brand Assets Used

### Colour Palette
| Name | Hex | Usage |
|---|---|---|
| Midnight | #0a0e17 | Body background |
| Deep Navy | #111827 | Alternate section backgrounds |
| Slate | #1e293b | Card backgrounds |
| Gold | #c9a96e | Accent, headings, CTAs, badges |
| Gold Light | #e8d5a8 | Hover states |
| Warm Stone | #d4c5a9 | Secondary text, outlines |
| Soft White | #f5f0e8 | Primary text |
| Cream | #faf7f0 | Highlight text |

### Typography
- **Headings:** Cormorant Garamond (Google Fonts) — elegant, therapeutic, warm
- **Body:** Inter (Google Fonts) — clean, modern, highly readable

### Photo Sources
- Profile photo: TheOrg CDN (Rodney's professional headshot)
- No other photos currently embedded — all visual interest comes from the design system (waves, gradients, cards)

---

## Recommendations for Rodney

### Immediate Actions
1. **Professional headshot** — replace the TheOrg photo with a high-res image of Rodney with instruments
2. **Real testimonials** — collect 3–5 from clients/participants and replace the placeholders
3. **Confirm email** — verify the contact email address
4. **ABN** — add Music Therapy Hub's ABN to the footer
5. **Contact form backend** — wire to Formspree (free tier) or a Make.com webhook

### Quick SEO Wins
1. **Google Search Console** — set up and submit the sitemap
2. **Google Business Profile** — claim/verify for Music Therapy Hub in St Kilda East
3. **Google Analytics 4** — add tracking tag to `<head>`

### Photography Needed
- Rodney playing singing bowls in a group setting
- Close-up of therapeutic instruments (bowls, gongs, chimes)
- Sound journey session in progress (participants lying down, atmospheric lighting)
- Rodney working with a child in a music therapy session (with consent)
- Studio/treatment room interior

### Phase 2 Suggestions
- **Event listings section** — pull upcoming sound journeys from Humanitix or Eventbrite
- **Blog** — 3 starter articles: "What to Expect at Your First Sound Journey", "Music Therapy vs Sound Healing: What's the Difference?", "How NDIS Funds Music Therapy"
- **Online booking integration** — Calendly or Acuity for individual sessions
- **Instagram feed embed** — show latest @poj.integral.sound posts
- **Video** — embed the SBS podcast or a short promo video in the hero/about section
- **Review widget** — Google Reviews integration once reviews accumulate

---

## Technical Notes

- **Stack:** Single-file HTML + CSS + JS (no dependencies, no build step)
- **Fonts:** Google Fonts CDN (Cormorant Garamond + Inter)
- **Responsive:** Mobile-first, breakpoint at 768px and 600px
- **Performance:** No frameworks, no images to load (except one profile photo), minimal JS
- **Accessibility:** Semantic HTML, aria-labels, keyboard-navigable FAQ, sufficient contrast ratios
- **Deployment-ready:** Drop into any static host (Cloudflare Pages, Netlify, GitHub Pages, Squarespace)
