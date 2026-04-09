# Music Therapy Hub × Integral Sound / Rodney Pollak Website — Changelog

## v4.0.0 — 2026-04-09
### Multi-page version (v4-multipage/)
Complete rebuild following the client's brand brief. Moved from single-page to full multi-page site under "Music Therapy Hub × Integral Sound" branding.

**New pages (8 total):**
- index.html — Redesigned homepage with client copy: "Regulate. Reset. Reconnect." tagline, 4-card service overview linking to subpages, signature statement, audience cards, approach section
- music-therapy.html — Clinical services page targeting carers, parents, NDIS carers. Full explainer, 8 audience cards, session types, NDIS information, clinical FAQ
- integral-sound.html — Experiential sound journey page. What to expect, instruments grid, session types (group $35 / private $250), upcoming events with schema.org Event markup
- workshops-events.html — New standalone page for retreats, festivals, collaborations. Past collaborations showcase (Wanderlust, Humans Being, AN/ARI, Giddy Garden, Very Special Kids), upcoming events, venue partnership pitch
- corporate-wellbeing.html — New arm not in original proposal. ROI-focused language, 3-step engagement process, monthly retainer model, from $450/session
- end-of-life.html — Sensitive palliative care & aged care page. Gentle tone, no aggressive CTAs. Legacy projects, family support, dementia care
- contact.html — Full contact page with form, map embed, booking types, practical FAQ
- pricing.html — Updated 6-card pricing grid matching new brand and nav structure

**Single-page version:**
- index-single.html — Condensed all-in-one scrolling version for client comparison. Same design system, all key sections in one flow

**Design & branding changes:**
- Brand name updated to "Music Therapy Hub × Integral Sound" (per client brief, not "Poj Integral Sound")
- Hero tagline: "Regulate. Reset. Reconnect." (client copy)
- Navigation expanded to 7 pages + Book Now CTA
- All pages share identical nav, footer, booking modal, accessibility toggle
- Consistent design system across all pages: midnight/navy/gold palette, Cormorant Garamond + Inter
- Schema.org markup on every page (HealthBusiness, MedicalTherapy, Event, FAQPage, LocalBusiness)
- NDIS badge and ABN on every page footer

**Technical:**
- All pages are self-contained single-file HTML (CSS + JS embedded)
- All JS passes syntax validation (balanced braces/parens)
- Responsive at 560/768/900px breakpoints
- Scroll reveal animations, sticky nav with backdrop blur, 3D hover effects
- Accessibility toggle on every page
- Booking modal with service pre-selection on every page

## v3.0.0 — 2026-04-08
- Service cards now open floating popup modals (replaced dropdown/accordion pattern)
- Service cards have 3D hover effects (translateY + scale + enhanced box-shadow)
- Audience cards also have 3D hover lift on hover
- Click anywhere on a service card to open the detail popup
- "Learn More" buttons replaced with subtle "Click to learn more" hint text
- Sound Library section: 4 digital session cards with mock audio player and purchase popup
- Separate pricing.html page (linked from footer only) with 6 pricing cards in 3x2 grid
- Accessibility toggle button (fixed bottom-left) — increases font size, line height, button targets
- Palliative & Aged Care photo swapped to SoundSoulMassage studio image
- "Practising at" trust bar restyled with gold borders, larger names, separator dots
- Scroll indicator now includes "scroll" text label below the animated line
- Heading orphan prevention via text-wrap:balance and non-breaking spaces
- Escape key closes all modals (service, sound, booking)
- NDIS funding note and badge on pricing page
- Footer now includes Pricing link

## v2.0.0 — 2026-04-07
- Removed all emojis — replaced with SVG icons throughout
- Added scraped photos from Sound Healing Melbourne, TheOrg, and corporate sessions
- Hero now features full-bleed background image with overlay
- Services: each card has a photo header, "Learn More" expandable with detailed write-up and session structure breakdown
- Added booking modal with service pre-selection, funding type selector, and full enquiry form
- All "Book" buttons open the booking modal pre-filled for that service
- 20-testimonial auto-scrolling carousel covering all life stages (paediatric, mental health, NDIS, palliative, aged care, corporate, sound journeys)
- Photo strip section with 4 scraped images in even grid
- Even grid distribution: services 3x2, audiences 3x2, photo strip 4x1
- SVG icons for all audience cards, contact details, and social links
- Responsive breakpoints for 3-col > 2-col > 1-col to maintain even rows

## v1.0.0 — 2026-04-07
- Full single-page website built from discovery research
- Sections: Hero, Trust Bar, As Seen In, About, Services (6 cards), Sound Journey feature, Who I Work With (6 audiences), Testimonials (3), FAQ (10 questions with schema), CTA Banner, Contact form, Footer
- SEO: Full meta tags, Open Graph, HealthBusiness + FAQPage schema markup, semantic HTML
- Design: Dark therapeutic palette (midnight/navy/gold/cream), Cormorant Garamond + Inter fonts, animated sound wave hero, scroll reveal animations
- Mobile-first responsive layout with hamburger nav
- NDIS registered provider badge and credentials
- Social links: Instagram, Facebook, LinkedIn

## v0.1.0 — 2026-04-07
- Project initialised
