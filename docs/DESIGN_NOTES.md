# Design Notes — La Peace

## 1. Target Audience
La Peace is designed for quality-conscious adult shoppers (ages 25–60) seeking timeless, understated wardrobe and home essentials rather than trend-driven fast fashion. Visitors include first-time gift buyers comparing budget tiers as well as returning clients booking tailoring appointments or requesting lifetime garment repairs. Because they value clarity, transparency, and calm browsing across phones, tablets, and desktops, the interface prioritizes generous whitespace, high-contrast typography, and zero visual clutter.

## 2. Persuasive Goal
**Goal:** Persuade visitors to invest in durable, heirloom pieces—and take the next step of exploring a curated gift, booking an appointment, or joining the monthly letter—by proving upfront service transparency and lifetime value.

**Persuasive Elements Used (Captology / Microsuasion):**
- **Benefit on first screen (`index.html`):** Complimentary shipping announcement bar (`Complimentary shipping over $300 · Free returns within 30 days`) paired with the hero value proposition (*"old-money tailoring, heirloom fabrics"*) and primary/secondary action buttons (`Shop Women`, `Shop Men`).
- **Honest social & budget cues (`index.html`):** Product badges (`Most gifted`, `Under $100`) and CSS-only budget filter pills (`All gifts`, `Under $100`, `$100 to $250`, `Over $250`) reduce choice overload (Hick's Law).
- **Free-shipping progress bar (`index.html`, `pages/bag.html`):** Native `<progress value="240" max="300">` visually shows how close a $240 scarf is to complimentary shipping.
- **Reduction & Tunneling (`index.html`, `pages/bag.html`):** Single-field 30%-off newsletter sign-up reduces friction (Fogg Behavior Model), and the 4-step checkout tunnel (`Bag → Address → Payment → Done`) breaks checkout into small, reversible steps with full cost visibility from step 1.
- **Trust & Service Grid (`index.html`):** *"The La Peace promise"* surfaces lifetime repairs, free optional gift wrap, 30-day returns, and 1-on-1 appointments before checkout.

## 3. Accessibility Self-Check (POUR)
1. **Perceivable — Contrast & Font Weight (`css/style.css`, `index.html`):**
   - *Barrier:* Decorative brand gold (`#B8975A`) on cream (`#FBF5E9`) measured `2.54:1`, failing WCAG 2.2 AA (`4.5:1`), and `300`-weight body text appeared thin at small sizes.
   - *Fix:* Introduced `--gold-text: #7E602B` (`5.38:1` on `#FBF5E9` and `4.94:1` on `#F4EBDA`), set body weight to `400` at `16px` (`18px` in `.prose`), and replaced CSS background image placeholders with semantic `<img>` elements carrying descriptive `alt` text.
2. **Operable — Keyboard Focus, Target Sizes & Motion (`css/style.css`, all pages):**
   - *Barrier:* Gold focus outlines on cream blended in (`~2.5:1`), small text links were hard to tap on mobile, and continuous motion/cursor trails can trigger discomfort for motion-sensitive users.
   - *Fix:* Added a `Skip to content` link, set high-contrast `:focus-visible` outlines (`--navy` on light surfaces, `--gold-soft` on navy), enforced `44px–48px` minimum tap targets (Fitts's Law), and wrapped all animations, transitions, cursor trails, and video playback inside `@media (prefers-reduced-motion: reduce)` fallbacks.
3. **Understandable — Inline Form Guidance & Active Wayfinding (`pages/contact.html`, `pages/order-tracking.html`, `pages/appointment.html`, `css/style.css`):**
   - *Barrier:* Generic error states scold users before they type or fail to explain expected formats (e.g., `LP-204816`).
   - *Fix:* Paired explicit `<label>` elements and `aria-describedby` hints (`.field-hint`) with specific `.field-error` messages triggered only via `:user-invalid` after interaction, and added `aria-current="page"` visual indicators in `<nav>` plus breadcrumbs on inner pages.
4. **Robust — Semantic HTML & Pure-CSS Progressive Enhancement (`index.html`, `pages/sustainability.html`, `css/style.css`):**
   - *Barrier:* Custom JavaScript widgets or `<div>`-soup layouts break for assistive technologies or when scripts fail.
   - *Fix:* Built every interactive pattern with native HTML5 semantics (`<details>`/`<summary>`, `<dialog>`/`popover`, `<progress>`, `<fieldset>`/`<legend>`, `<nav>`, `<main>`, `<table>` with `<th scope="col">`) and guarded modern CSS (`::scroll-button`, `:target-current`, `animation-timeline`) with `@supports` fallbacks.

## 4. Design Trade-offs
1. **Pure HTML5 + CSS3 vs. JavaScript Interactivity:**
   - *Chose:* Zero-JavaScript architecture using native `popover`, `:target`, `:has()`, and `<details>`.
   - *Gave up:* Dynamic client-side shopping cart state (updating item quantities or persisting form inputs across page reloads) and smooth pointer-tracking WebGL cursor trails.
   - *Why (Sustainability & Reliability):* Eliminating scripts guarantees zero runtime errors, instant page loads, minimal energy/bandwidth overhead, and full compliance with the course's HTML5/CSS3 specification.
2. **Dropdown Navigation vs. Flat Top-Level Link Bar (`css/style.css`, all pages):**
   - *Chose:* Grouping the 18 pages under four semantic dropdown categories (`Collections`, `The House`, `Client Services`, `Legal`) alongside `Home`, `Help & FAQ`, and `Sale`.
   - *Gave up:* Showing all 18 page titles simultaneously on a single crowded header row.
   - *Why (Usability):* Keeps every page directly reachable from `<nav>` on every page while preventing cognitive overload (Hick's Law) and header wrapping across `1366px`, `768px`, and `360px` screens.

## 5. Ethical Consideration
All persuasive elements on La Peace are strictly **honest and non-coercive**: there are no fake scarcity timers (*"Only 2 left!"*), no confirm-shaming copy on sign-ups, and no pre-ticked add-ons (gift wrapping in `bag.html` and email marketing in `account.html` start unticked). All forms avoid `name` server transmission and clearly disclose on-screen that La Peace is a fictional academic demonstration collecting no personal data.

## 6. Credits
- **Typography:** *Cormorant Garamond* and *Jost* served via [Google Fonts](https://fonts.google.com/).
- **External Reference Standards Cited:** [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/), [The Woolmark Company](https://www.woolmark.com/), [Textile Exchange](https://textileexchange.org/), and [OEKO-TEX](https://www.oeko-tex.com/).
- **Footer Quote:** Aristotle (*"We are what we repeatedly do. Excellence, then, is not an act, but a habit."* — commonly attributed paraphrase of Nicomachean Ethics).
- **Images, Video & Copy:** Custom illustrations, product photography (`images/women.jpg`, `images/men.png`, `images/home.jpg`, `images/gift-1.jpg`–`gift-6.jpg`, `images/little-heirs-poster.jpg`), looping animation (`media/little-heirs.mp4`), fictional 2026 sustainability benchmark data, and copy prepared for this HUMCOM1 class project.
