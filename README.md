# HANDOFF: La Peace — Quiet Luxury Fashion & Home

---

## 1. Student Information

- **Name:** Albolera, Lance Jastine
- **Course & Section:** BSIT · HUMCOM1 - IDA-3
- **Root Folder Name:** `Albolera_LanceJastine_LaPeace` *(Submission ZIP: `HUMCOM1_IDA-3_Albolera_LanceJastine.zip`)*
- **Date of Week 1 Check:** December 9, 2026
- **No-Switch Policy:** [x] I understand that my theme is LOCKED after the Week 1 check and I cannot change it later.

---

## 2. UX Project Proposal

### 2.1 User Problem
Many online shoppers looking for long-lasting wardrobe and home essentials find it hard to browse luxury e-commerce sites because pages are cluttered with pop-ups, hidden shipping fees, fake urgency countdowns, and low-contrast typography. La Peace helps by offering a calm, transparent, pure-HTML5/CSS3 storefront where shipping thresholds, return policies, sizing guidance, and lifetime repair commitments are stated upfront without dark patterns.

### 2.2 Target Audience
- **Age range:** 25–60 years old
- **Who they are:** Quality-conscious adult shoppers, gift buyers, and returning tailoring clients seeking durable wardrobe and home pieces
- **Devices they use:** Smartphones (`360px`), tablets (`768px`), and desktop/laptop screens (`1366px`)
- **Internet access:** Home broadband and mobile data (kept lightweight with zero JavaScript frameworks)
- **Accessibility needs:** High color contrast (`>= 4.5:1`), readable `16px–18px` body text, visible keyboard focus indicators, `prefers-reduced-motion` support, and clear form validation hints
- **How this affects my design:** 44–48px touch targets (Fitts's Law), pure-CSS dropdown navigation reaching all 18 pages, progressive budget filtering (Hick's Law), inline `:user-invalid` guidance, and high-contrast `--navy` / `--ink` / `--gold-text` palette on warm `--cream`

### 2.3 Chosen Aesthetic Theme
- **Theme name:** La Peace — Quiet Luxury
- **3 mood words:** calm, timeless, editorial
- **Why this theme fits my users:** A restrained palette of deep navy, warm cream, and muted gold mirrors the craftsmanship of heirloom tailoring and avoids visual noise, keeping focus on product details, clear policies, and effortless navigation.

### 2.4 Interface Goals
1. Users can reach any of the 18 pages—including collections, client services, Help & FAQ, and legal policies—within 2 clicks from the main `<nav>` bar on every page.
2. Users can filter gifts by budget, inspect product details in native HTML `popover` quick views, and complete validated forms (Contact, Order Tracking, Book an Appointment, Account, Privacy Request) with specific inline error feedback.
3. Users can read all editorial, legal, and sustainability data content—including the benchmark bar chart and matching `<table>`—comfortably at `360px`, `768px`, and `1366px` without sideways scrolling.

---

## 3. Design Tokens Summary

| Token Name | Value | Where I Use It |
| :--- | :--- | :--- |
| `--navy` | `#2B3D63` | Primary buttons, headings, header icons, footer background, focus outlines |
| `--navy-deep` | `#1F2D4B` | Hero campaign background gradient |
| `--gold-text` | `#7E602B` | Accessible eyebrows, subtitles, active nav highlights (`5.38:1` on cream) |
| `--gold` | `#B8975A` | Decorative rules, link underline accents, callout borders |
| `--gold-soft` | `#D9C29A` | Gold text & focus rings on dark `--navy` surfaces (`6.22:1`) |
| `--cream` | `#FBF5E9` | Main page background and light text on navy |
| `--paper` | `#F4EBDA` | Alternating section bands, table zebra rows, chart container |
| `--ink` | `#1C2438` | Main body copy (`14.23:1` on cream) |
| `--sale-red` | `#8C3B2E` | Sale navigation cue and inline form validation errors (`6.96:1` on cream) |
| `--display` / `--serif` | `"Cormorant Garamond", "Garamond", serif` | Display headings, pull quotes, editorial serif copy |
| `--sans` | `"Jost", "Segoe UI", sans-serif` | Body text, navigation links, buttons, form controls |
| Base Body Size | `16px` (`18px` in `.prose`) | Global readable text size across all pages |
| `--gutter` | `clamp(1rem, 4vw, 3rem)` | Responsive horizontal page padding |

---

## 4. Folder Structure & List of Pages (18 Total)

```plaintext
Albolera_LanceJastine_LaPeace/
├── index.html
├── README.md
├── css/
│   └── style.css
├── docs/
│   └── DESIGN_NOTES.md
├── images/
│   ├── gift-1.jpg ... gift-6.jpg
│   ├── home.jpg
│   ├── little-heirs-poster.jpg
│   ├── men.png
│   └── women.jpg
├── media/
│   └── little-heirs.mp4
└── pages/
    ├── accessibility.html
    ├── account.html
    ├── appointment.html
    ├── bag.html
    ├── careers.html
    ├── company-information.html
    ├── contact.html
    ├── craftsmanship.html
    ├── order-tracking.html
    ├── our-story.html
    ├── privacy-choices.html
    ├── privacy-request.html
    ├── privacy.html
    ├── shipping-returns.html
    ├── sustainability.html
    ├── terms.html
    └── wishlist.html
```

### Page Inventory
1. `index.html` — Home (hero, Women/Men duo, Gift Edit carousel & quick-view popovers, Little Heirs video, Maison section, La Peace promise grid, 30% sign-up form, FAQ accordion, Help popover, 4-step Bag drawer)
2. `pages/our-story.html` — Our Story (1962 tailoring heritage and quiet-design philosophy)
3. `pages/craftsmanship.html` — Craftsmanship (cloth sourcing, hand-sewn details, lifetime repairs)
4. `pages/sustainability.html` — Sustainability (longevity commitments, 2026 benchmark bar chart, and matching semantic `<table>`)
5. `pages/careers.html` — Careers (open atelier and digital roles with `<details>` accordions)
6. `pages/contact.html` — Contact Us (validated enquiry form + phone/email/flagship details)
7. `pages/shipping-returns.html` — Shipping & Returns (rates, timelines, 3-step return guide, refund policy)
8. `pages/order-tracking.html` — Order Tracking (regex-validated `LP-######` lookup and 4-stage progress bar)
9. `pages/appointment.html` — Book an Appointment (multi-input validated booking form with radio, select, date `min`, email, textarea)
10. `pages/bag.html` — Your Bag (standalone 4-step checkout flow with free-shipping `<progress>` bar)
11. `pages/account.html` — Your Account (sign-in and registration forms with `minlength="8"` validation)
12. `pages/wishlist.html` — Wishlist (saved items grid reusing shared product card styles)
13. `pages/company-information.html` — Company Information (brand entity details and demo disclaimer)
14. `pages/terms.html` — Terms of Use (numbered clauses with sticky table of contents)
15. `pages/privacy.html` — Privacy Notice (data handling, cookies, retention, user rights)
16. `pages/privacy-request.html` — Privacy Rights Request (validated rights submission form)
17. `pages/accessibility.html` — Accessibility Statement (WCAG 2.2 AA status, built-in features, known limitations)
18. `pages/privacy-choices.html` — Your Privacy Choices (accessible switch toggles for consent preferences)

---

## 5. Progress Log

- [x] **Week 1:** Project folder structured, `:root` design tokens defined, UX proposal & quiet-luxury theme locked
- [x] **Week 2:** Semantic HTML5 across 18 pages, shared `css/style.css`, validated forms, responsive Grid/Flexbox layouts
- [x] **Final Build:** Converted all media to semantic `<img>` tags with `alt` text, removed all inline styles and reduced fonts to 2 families, added full `<nav>` dropdown reachability with `aria-current="page"`, added Sustainability bar chart + `<table>`, added 4 external links, and wrote `docs/DESIGN_NOTES.md`

---

## 6. Handoff Notes

- **What is finished:** All 18 HTML5 pages, single shared `css/style.css` (0 inline styles, 2 font families), 22 `<img>` elements with `alt` text, `<video>` showcase, Sustainability chart + semantic `<table>`, 4 external reference links, full `<nav>` dropdowns with `aria-current="page"`, Help popover + FAQ contact details, and `docs/DESIGN_NOTES.md`.
- **What is not finished yet:** Initializing and pushing the GitHub repository with descriptive commits and packaging the final clean ZIP archive (`HUMCOM1_IDA-3_Albolera_LanceJastine.zip`).
- **Known problems or bugs:** None detected in automated HTML/link/contrast checks; perform a final visual pass in desktop browser (`1366px`, `768px`, `360px`) and W3C Nu HTML Validator prior to submission.
- **Next steps:**
  1. Remove dev artifacts (`.impeccable/`, `.playwright-mcp/`, `images/Thumbs.db`, `images/README.txt`) and rename root folder to `Albolera_LanceJastine_LaPeace`.
  2. Push to GitHub and verify the repository link is public.
  3. Compress into `HUMCOM1_IDA-3_Albolera_LanceJastine.zip` and submit both GitHub link and ZIP to Blackboard on or before December 10, 2026.

---

## 7. Sources and Credits

- Google Fonts. (2026). *Cormorant Garamond* & *Jost*. https://fonts.google.com/
- W3C. (2023). *Web Content Accessibility Guidelines (WCAG) 2.2*. https://www.w3.org/TR/WCAG22/
- The Woolmark Company. (2026). *Wool Quality Standards*. https://www.woolmark.com/
- Textile Exchange. (2026). *Fibre & Materials Sustainability Frameworks*. https://textileexchange.org/
- OEKO-TEX. (2026). *Standard 100 Textile Testing*. https://www.oeko-tex.com/
- Aristotle (attributed paraphrase). *"We are what we repeatedly do. Excellence, then, is not an act, but a habit."*
- Custom brand illustrations, product images (`images/`), looping video (`media/little-heirs.mp4`), fictional benchmark dataset, and editorial copy created for HUMCOM1.
