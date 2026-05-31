# Product Requirements Document (PRD)
## Sankara Jyoti Eye Institute — Website Rebuild

**Version:** 1.0
**Date:** 31 May 2026
**Owner:** [Your Name / Agency]
**Status:** Approved for build
**Design direction:** Clean · Clinical · Trustworthy (medical)

---

## 1. Purpose & Goals

Rebuild the Sankara Jyoti Eye Institute website as a fast, modern, trustworthy
static site that **converts visitors into booked appointments** and ranks for
**local + AI search**.

### Primary goal
Increase appointment calls and online bookings across both branches
(Khardah & New Town, Kolkata).

### Success metrics (post-launch)
- Calls from Google Business Profile (per branch)
- Click-to-call / WhatsApp taps on site
- Appointment form submissions
- Local pack & keyword visibility
- New Google reviews per month

### Non-goals (for v1)
- E-commerce / payments
- Patient login / portal
- Multilingual versions (can be phase 2)

---

## 2. Tech Stack & Constraints

| Item | Decision | Why |
|------|----------|-----|
| **Type** | Static site (HTML5 + CSS + vanilla JS) | Deploys free on GitHub Pages; no build step; easy to replicate in Antigravity; portable to WordPress later |
| **CSS** | Single hand-written `styles.css` using CSS custom properties (design tokens) | Consistent design system; no framework lock-in; easy edits |
| **JS** | Minimal vanilla JS (`main.js`) for mobile nav, FAQ accordions, sticky CTA | No dependencies; fast |
| **Icons** | Inline SVG (lightweight) or Lucide via CDN | Crisp, scalable |
| **Fonts** | Google Fonts: **Inter** (body/UI) + **Lora** (headings, optional) | Clean, professional, free |
| **Hosting (preview)** | GitHub Pages | Free shareable client preview link |
| **Hosting (production)** | TBD after approval — GitHub Pages (custom domain) OR port to WordPress | Decided after client signs off |
| **Build step** | NONE | Plain files load directly; GitHub Pages serves as-is |

> **Rule:** No build tooling, no npm dependencies in the shipped site. Every page is a
> standalone `.html` file linking the shared `styles.css` + `main.js`. This is what makes
> page replication trivial in Antigravity.

---

## 3. Repository Structure

```
sankara-jyoti-website/
├── index.html                  # Home (GOLDEN PAGE — built on Opus)
├── about.html
├── contact.html
├── services/
│   ├── cataract.html           # Service template (GOLDEN PAGE — built on Opus)
│   ├── glaucoma.html
│   ├── diabetic-retinopathy.html
│   └── comprehensive-eye-care.html
├── locations/
│   ├── new-town.html
│   └── khardah.html
├── blog/
│   ├── index.html              # Blog listing
│   └── posts/                  # Individual articles
├── assets/
│   ├── css/styles.css          # Design system + all components
│   ├── js/main.js              # Nav, accordion, sticky CTA
│   └── img/                    # Images (WebP preferred)
├── sitemap.xml
├── robots.txt
├── 404.html
├── CNAME                       # (only if using custom domain)
└── docs/
    ├── PRD.md                  # THIS FILE
    └── DESIGN-SYSTEM.md        # Quick design-token reference
```

> **Golden pages** (built first, on Opus): `index.html` and `services/cataract.html`.
> All other pages are replicated from these two templates in Antigravity.

---

## 4. Sitemap & Page Inventory

| Page | URL | Priority | Built by |
|------|-----|----------|----------|
| Home | `/` | HIGH | **Opus (golden)** |
| Cataract Surgery | `/services/cataract.html` | HIGH | **Opus (golden)** |
| Glaucoma Treatment | `/services/glaucoma.html` | HIGH | Antigravity (from cataract template) |
| Diabetic Retinopathy | `/services/diabetic-retinopathy.html` | HIGH | Antigravity |
| Comprehensive Eye Care | `/services/comprehensive-eye-care.html` | MED | Antigravity |
| New Town (location) | `/locations/new-town.html` | HIGH | Antigravity |
| Khardah (location) | `/locations/khardah.html` | HIGH | Antigravity |
| About | `/about.html` | MED | Antigravity |
| Contact | `/contact.html` | HIGH | Antigravity |
| Blog index | `/blog/index.html` | MED | Antigravity |
| Blog post template | `/blog/posts/*.html` | MED (ongoing) | Antigravity |
| 404 | `/404.html` | LOW | Antigravity |

---

## 5. Global Components (used on every page)

### 5.1 Top utility bar (thin, above header)
- Left: "Open till 8 PM" + small clock icon
- Right: click-to-call both branches + email
- Hidden on small mobile (kept in header instead)

### 5.2 Header / Navigation (sticky)
- Logo (left)
- Nav: Home · About · Services (dropdown) · Locations (dropdown) · Patient Education (Blog) · Contact
- Primary CTA button (right): **"Book Appointment"**
- Mobile: hamburger → full-screen menu; persistent click-to-call

### 5.3 Sticky mobile CTA bar (bottom, mobile only)
- Two buttons: **Call Now** | **WhatsApp** (and/or Book)

### 5.4 Footer
- Column 1: Logo + one-line description + Sankara Nethralaya association line
- Column 2: Quick links (services)
- Column 3: Both branch addresses + phones + hours
- Column 4: Social (Facebook, YouTube) + "Book Appointment" CTA
- Bottom bar: © {CURRENT YEAR} Sankara Jyoti Eye Institute · Privacy · Sitemap
- **Copyright year must be current (no hardcoded 2019).**

### 5.5 Trust strip (reusable band)
A horizontal band of trust signals reused across pages:
`Sankara Nethralaya associated` · `10,000+ patients` · `VISION 2020 member` · `ICC member` · `Open till 8 PM`

---

## 6. Page Specifications

### 6.1 Home (`index.html`) — GOLDEN
Sections in order:
1. **Hero** — Headline (e.g. "Trusted Eye Care in New Town & Khardah, Kolkata"), subhead (affordable, expert, open till 8 PM), primary CTA (Book Appointment) + secondary (Call Now). Calm clinical hero image or subtle gradient.
2. **Trust strip** (5.5)
3. **Services grid** — 4–6 cards (Cataract, Glaucoma, Diabetic Retinopathy, Comprehensive Eye Care, Optical, …) each linking to its page.
4. **Why choose us** — 6 differentiators (comprehensive consultation, affordable, qualified doctors, professional staff, extended hours, 10,000+ patients) as icon cards.
5. **Doctors / pedigree** — short band emphasizing Sankara Nethralaya association + link to About.
6. **Two locations** — side-by-side cards (New Town, Khardah) with address, hours, phone, "Get Directions" + map embed.
7. **Testimonials** — 3 patient quotes (carousel or grid).
8. **Latest from Patient Education** — 3 recent blog cards.
9. **Final CTA band** — "Book your eye check-up today" + phone + form/button.

### 6.2 Service page template (`services/cataract.html`) — GOLDEN
Reusable structure for ALL service pages:
1. **Breadcrumb** (Home › Services › Cataract)
2. **Service hero** — H1 with service + location, short intro, Book CTA.
3. **Overview** — what the condition/service is (patient-friendly).
4. **Symptoms / when to see a doctor** — checklist.
5. **Treatment / what we offer** — bullets + brief process.
6. **Why Sankara Jyoti for this** — pedigree, tech, affordability.
7. **FAQ accordion** — 5–8 Q&As (with FAQPage schema).
8. **CTA band** + click-to-call.
> To create other service pages in Antigravity: copy this file, swap the content + schema fields. Keep the structure identical.

### 6.3 Location page template (`locations/new-town.html`)
1. Breadcrumb
2. Hero: "Eye Doctor & Hospital in New Town, Kolkata"
3. Address, hours, phone, directions button
4. Embedded Google Map
5. Services available at this branch
6. How to reach (landmarks/transport)
7. Branch photos
8. CTA band
> Schema: `LocalBusiness` / `MedicalClinic` per branch.

### 6.4 About (`about.html`)
Mission, the Sankara Nethralaya association story, milestones (10,000+ patients, VISION 2020, ICC), doctor profiles (name, qualification, specialty, photo — **E-E-A-T**), facilities.

### 6.5 Contact (`contact.html`)
Both branches (address, phone, email, hours, map), appointment form (Name, Phone, Branch, Service, Preferred date, Message), click-to-call, WhatsApp.
> Static form options: Formspree / Google Forms embed / `mailto:` fallback. Document choice.

### 6.6 Blog (`blog/index.html` + posts)
Listing grid (title, excerpt, date, category, read-more). Post template: title H1, meta, body, FAQ block, related services links, CTA. First 12 article titles are in the Technical Audit, section 5.2.

---

## 7. Design System

> Full token reference also in `docs/DESIGN-SYSTEM.md`. These are implemented as CSS
> custom properties at the top of `styles.css`.

### 7.1 Color palette (clean / clinical / trustworthy)
| Token | Hex | Use |
|-------|-----|-----|
| `--color-primary` | `#1565C0` | Medical blue — primary actions, links |
| `--color-primary-dark` | `#0D47A1` | Hover, headers |
| `--color-accent` | `#00897B` | Teal — secondary accents, highlights |
| `--color-ink` | `#1A2330` | Headings text |
| `--color-body` | `#3E4A59` | Body text |
| `--color-muted` | `#6B7785` | Secondary text |
| `--color-line` | `#E3E8EF` | Borders, dividers |
| `--color-bg` | `#FFFFFF` | Page background |
| `--color-bg-soft` | `#F5F8FC` | Section background (cool, clean) |
| `--color-bg-tint` | `#E8F1FB` | Cards, callouts |
| `--color-success` | `#2E7D32` | Positive / confirmations |
| `--color-cta` | `#1565C0` | Book button (primary) |
| `--color-cta-call` | `#00897B` | Call button (secondary) |

> Keep it predominantly **white with cool blue/teal accents and generous whitespace.**
> Avoid heavy/dark backgrounds, avoid more than 2 accent colors per view.

### 7.2 Typography
- **Body/UI:** Inter (400, 500, 600, 700)
- **Headings:** Lora (600/700) *optional* — or Inter for a more modern flat look
- Base size: 16px (1rem). Line-height 1.6 body, 1.25 headings.
- Scale: h1 2.5–3rem · h2 2rem · h3 1.5rem · h4 1.25rem · small 0.875rem
- Max content width: 1140px; text measure ~70ch.

### 7.3 Spacing & layout
- Spacing scale (rem): 0.25, 0.5, 0.75, 1, 1.5, 2, 3, 4, 6
- Section vertical padding: 4–6rem desktop / 2.5–3rem mobile
- Container: max-width 1140px, side padding 1.25rem
- Grid: CSS grid/flex; cards in `repeat(auto-fit, minmax(260px, 1fr))`

### 7.4 Components & styles
- **Buttons:** radius 8px, padding .75rem 1.5rem, weight 600. Primary = solid blue; secondary = outline/teal; clear hover/focus states.
- **Cards:** white, 1px `--color-line` border, radius 12px, soft shadow, hover lift.
- **Icons:** 24–32px, `--color-primary`/`--color-accent`.
- **Shadows:** subtle only — `0 1px 3px rgba(16,42,67,.08)`, hover `0 6px 20px rgba(16,42,67,.10)`.
- **Focus:** visible 2px outline `--color-primary` (accessibility).

### 7.5 Imagery
- Real clinic/eye-care photos; avoid cheesy stock. WebP, compressed, correct dimensions.
- Every meaningful image needs descriptive `alt` text.

---

## 8. SEO Requirements (NON-NEGOTIABLE — applies to every page)

### 8.1 On-page (per page)
- Unique `<title>` (~55–60 chars) and `<meta name="description">` (~150–160 chars) — use the table in Technical Audit §3.
- Exactly one `<h1>` containing primary keyword + location.
- Logical heading order (no skipped levels).
- Descriptive `alt` on all images.
- Clean, descriptive URLs (already reflected in file structure).
- Open Graph + Twitter card tags (title, description, image, url).
- `<link rel="canonical">` on every page.
- `lang="en"`, proper `<meta charset>` + viewport.
- Internal links: service ↔ location ↔ blog.

### 8.2 Structured data (JSON-LD) — by page type
| Page | Schema |
|------|--------|
| All pages | `BreadcrumbList`, site-level `MedicalOrganization` (in footer/home) |
| Home | `MedicalOrganization` / `MedicalClinic` |
| Service pages | `MedicalProcedure` (or `MedicalWebPage`) + `FAQPage` |
| Location pages | `LocalBusiness` / `MedicalClinic` (one per branch, with `address`, `geo`, `openingHours`, `telephone`) |
| About | `Physician` for each doctor |
| Blog post | `Article` / `MedicalWebPage` + `FAQPage` |

> Validate all schema with Google Rich Results Test before launch.

### 8.3 Site-level
- `sitemap.xml` listing all pages.
- `robots.txt` allowing crawl + pointing to sitemap.
- Custom `404.html`.
- HTTPS (automatic on GitHub Pages).

### 8.4 Performance budget (Core Web Vitals)
- LCP < 2.5s, CLS < 0.1, INP < 200ms.
- Compress/lazy-load images; set width/height to avoid layout shift.
- Inline critical CSS optional; defer non-critical JS.
- Limit web fonts to needed weights.

### 8.5 Business / NAP consistency
Name, Address, Phone identical everywhere (site + GBP + directories):
- **Khardah:** [full address] · +91 98302 29622
- **New Town:** [full address] · +91 98747 42422
- **Email:** sankaraeyeinstitute@gmail.com
> Fill exact addresses from the client before launch.

---

## 9. Accessibility (WCAG AA)
- Color contrast AA (the palette above passes for text on white).
- All interactive elements keyboard-accessible with visible focus.
- `alt` text on images; `aria-label` on icon-only buttons.
- Form labels associated with inputs.
- Respect `prefers-reduced-motion` for any animation.

---

## 10. Build Order (Option 2 — Hybrid)

1. **[Opus]** `styles.css` design system + global components (header, footer, buttons, cards, trust strip, sticky CTA).
2. **[Opus]** `index.html` — golden home page (full sections, schema, SEO).
3. **[Opus]** `services/cataract.html` — golden service template (full, with FAQ schema).
4. **[Opus]** `main.js`, `robots.txt`, `sitemap.xml`, `404.html`.
5. **[Antigravity]** Replicate remaining service pages from `cataract.html`.
6. **[Antigravity]** Build both location pages, about, contact, blog from templates.
7. **[You]** Push to GitHub → enable Pages → share preview link with client.

### How to replicate a page in Antigravity (give it this instruction)
> "Using `services/cataract.html` as the exact template, create `services/glaucoma.html`.
> Keep the identical layout, header, footer, and component structure. Replace only the
> page content, `<title>`, meta description, canonical URL, H1, body copy, FAQ items, and
> the JSON-LD schema fields to be about **glaucoma treatment**. Follow `docs/PRD.md`
> sections 6.2 and 8 for requirements."

---

## 11. Deployment to GitHub Pages (free client preview)

1. Create a GitHub repo (e.g. `sankara-jyoti-website`), public.
2. `git init` → commit all files → push to `main`.
3. Repo **Settings → Pages → Source: Deploy from branch → `main` / root**.
4. Wait ~1 min → preview live at `https://<username>.github.io/sankara-jyoti-website/`.
5. Share that link with the client.
6. (Optional) Custom domain: add `CNAME` file with the domain, set DNS, enable "Enforce HTTPS".

---

## 12. Acceptance Criteria (definition of done)

- [ ] All pages built and internally linked; no broken links.
- [ ] Every page has unique title, meta description, canonical, OG tags.
- [ ] One H1 per page; logical headings; all images have alt text.
- [ ] JSON-LD present per §8.2 and passes Rich Results Test.
- [ ] `sitemap.xml`, `robots.txt`, `404.html` present.
- [ ] Footer copyright = current year; both branches' NAP correct & consistent.
- [ ] Mobile responsive; sticky mobile call/WhatsApp/book works.
- [ ] PageSpeed Insights: passes Core Web Vitals (mobile).
- [ ] Accessibility: keyboard nav + visible focus + AA contrast.
- [ ] "Book Appointment" + click-to-call visible on every page.
- [ ] Deployed to GitHub Pages; preview link works.

---

## 13. Open Items to Confirm With Client
- Exact full addresses for both branches.
- Final logo file (SVG/PNG, high-res).
- Real photos (clinic, doctors, equipment) + permission to use.
- Doctor names, qualifications, specialties (for E-E-A-T profiles).
- Appointment form handler choice (Formspree / Google Form / WhatsApp).
- Production hosting decision (GitHub Pages vs WordPress) after approval.
