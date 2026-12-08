# Design Notes — La Peace

- **Author:** Albolera, Lance Jastine
- **Course & Section:** BSIT · HUMCOM1 - IDA-3
- **Project:** La Peace — Quiet Luxury Fashion & Home

---

## 1. Target Audience
La Peace is designed for quality-conscious adult shoppers (ages 25–60) seeking timeless, understated wardrobe and home essentials rather than trend-driven fast fashion. Visitors include first-time gift buyers comparing budget tiers as well as returning clients booking tailoring appointments or requesting lifetime garment repairs. Because they value clarity, transparency, and calm browsing across phones (`360px`), tablets (`768px`), and desktops (`1366px`), the interface prioritizes generous whitespace, high-contrast typography, and zero visual clutter.

---

## 2. Persuasive Goals & Elements
**Persuasive Goal:** Persuade visitors to invest in durable, heirloom pieces—and take the next step of exploring a curated gift, booking an appointment, or joining the monthly letter—by proving upfront service transparency and lifetime value.

**Persuasive Elements Used (Captology / Microsuasion):**
- **Upfront benefit on first screen (`index.html`):** Complimentary shipping announcement bar (`Complimentary shipping over $300 · Free returns within 30 days`) paired with the hero value proposition (*"old-money tailoring, heirloom fabrics"*) and clear action buttons (`Shop Women`, `Shop Men`).
- **Honest social & budget cues (`index.html`):** Product badges (`Most gifted`, `Under $100`) and CSS-only budget filter pills (`All gifts`, `Under $100`, `$100 to $250`, `Over $250`) reduce choice overload (Hick's Law).
- **Free-shipping progress bar (`index.html`, `pages/bag.html`):** Native `<progress value="240" max="300">` visually shows how close a $240 scarf is to complimentary shipping.
- **Reduction & Tunneling (`index.html`, `pages/bag.html`):** Single-field 30%-off newsletter sign-up minimizes friction (Fogg Behavior Model), and the 4-step checkout tunnel (`Bag → Address → Payment → Done`) breaks checkout into small, reversible steps with full cost visibility from step 1.
- **Service Promise Grid (`index.html`):** *"The La Peace promise"* surfaces lifetime repairs, free optional gift wrap, 30-day returns, and 1-on-1 appointments before checkout.
- **Action-oriented CTAs & step-by-step guidance (`pages/appointment.html`, `pages/shipping-returns.html`, `pages/order-tracking.html`):** Clear button labels (`Request appointment`, `Track order`, `Send message`, `Add to bag`) and a 3-step return checklist reduce uncertainty.

---

## 3. Accessibility Self-Check (4 POUR Principles)

1. **Perceivable — Contrast, Font Weight & Image Alternatives (`css/style.css`, `index.html`, `pages/`):**
   - *Barrier found:* Decorative brand gold (`#B8975A`) on cream (`#FBF5E9`) measured `2.54:1`, failing WCAG 2.2 AA (`4.5:1`), `300`-weight body text was too thin at small sizes, and image containers initially used CSS background variables without `<img>` elements.
   - *Fix made:* Introduced `--gold-text: #7E602B` (`5.38:1` on `#FBF5E9` and `4.94:1` on `#F4EBDA`), set body weight to `400` at `16px` (`18px` in `.prose`), replaced CSS `--img` placeholders with 22 semantic `<img>` tags carrying descriptive `alt` text, and paired the Sustainability bar chart with a matching `<table>`.

2. **Operable — Keyboard Focus, Target Sizes & Motion Control (`css/style.css`, all 18 pages):**
   - *Barrier found:* Gold focus outlines on cream blended in (`~2.5:1`), small links were difficult to tap on mobile, and continuous animations or cursor trails can cause discomfort for motion-sensitive users.
   - *Fix made:* Added a `Skip to content` link, set high-contrast `:focus-visible` outlines (`--navy` on light backgrounds, `--gold-soft` on navy), enforced `44px–48px` minimum tap targets (Fitts's Law), made `<nav>` dropdowns keyboard-accessible via `:focus-within`, and wrapped animations, transitions, cursor trails, and video inside `@media (prefers-reduced-motion: reduce)` fallbacks.

3. **Understandable — Inline Form Guidance & Wayfinding (`pages/contact.html`, `pages/order-tracking.html`, `pages/appointment.html`, `css/style.css`):**
   - *Barrier found:* Forms lacked visible context for format rules (such as order code `LP-204816`), and users needed clear orientation across 18 pages.
   - *Fix made:* Paired explicit `<label>` elements and `aria-describedby` hints (`.field-hint`) with specific `.field-error` messages triggered only via `:user-invalid` after user interaction, added breadcrumbs on every inner page, and marked the active page in `<nav>` using `aria-current="page"` with visible underlines.

4. **Robust — Semantic HTML5 & Progressive CSS Enhancement (`index.html`, `pages/sustainability.html`, `css/style.css`):**
   - *Barrier found:* Custom JavaScript widgets or non-semantic containers can fail for assistive technologies or when scripts are blocked.
   - *Fix made:* Built every interactive feature with native HTML5 semantics (`<details>`/`<summary>`, `popover`, `<progress>`, `<fieldset>`/`<legend>`, `<nav>`, `<main>`, `<table>` with `<th scope="col">`) and guarded newer CSS selectors (`::scroll-button`, `:target-current`, `animation-timeline`) inside `@supports` blocks.

---

## 4. Two Design Trade-offs

1. **Pure HTML5 + CSS3 vs. JavaScript Interactivity:**
   - *What we chose:* Zero-JavaScript architecture using native HTML `popover`, `:target`, `:has()`, and `<details>`.
   - *What we gave up:* Persistent client-side cart state (dynamically adding/removing items or saving form entries across reloads) and smooth pointer-tracking WebGL cursor trails.
   - *Why (Sustainability & Reliability):* Eliminating JavaScript ensures zero runtime errors, fast page loads on slow connections, minimal energy/bandwidth footprint, and strict adherence to the course's HTML5/CSS3 specification.

2. **Grouped Dropdown Navigation vs. Flat Single-Row Links (`css/style.css`, all 18 pages):**
   - *What we chose:* Grouping the 18 pages into four semantic `<nav>` dropdowns (`Collections`, `The House`, `Client Services`, `Legal`) alongside `Home`, `Help & FAQ`, and `Sale`.
   - *What we gave up:* Displaying all 18 page names side by side in a single flat header row.
   - *Why (Usability):* Keeps every page reachable from `<nav>` on every page while preventing header wrapping, horizontal overflow on `360px` screens, and choice overload (Hick's Law).

---

## 5. Ethical Considerations
All persuasive patterns on La Peace are **honest, transparent, and non-coercive**:
- No dark patterns: no fake countdown timers, no invented scarcity (*"Only 2 left!"*), no confirm-shaming opt-out copy, and no pre-ticked checkboxes (gift wrapping in `bag.html` and email marketing in `account.html` start unticked).
- Upfront pricing: shipping thresholds (`$300` complimentary, `$15` below) and total costs appear in the announcement bar, quick views, and step 1 of the bag drawer.
- Privacy & academic transparency: forms omit server submission (`name` attributes omitted on non-radio inputs) so no personal data is transmitted or stored, and every legal/checkout view explicitly notes that La Peace is a fictional class demonstration.

---

## 6. Credits
- **Typography:** *Cormorant Garamond* and *Jost* via [Google Fonts](https://fonts.google.com/).
- **Accessibility & Industry Standards Referenced:** [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/), [The Woolmark Company](https://www.woolmark.com/), [Textile Exchange](https://textileexchange.org/), and [OEKO-TEX](https://www.oeko-tex.com/).
- **Footer Quote:** Aristotle (attributed paraphrase: *"We are what we repeatedly do. Excellence, then, is not an act, but a habit."*).
- **Visual Media, Data & Copy:** Bespoke brand illustrations, product images (`images/women.jpg`, `images/men.png`, `images/home.jpg`, `images/gift-1.jpg`–`gift-6.jpg`, `images/little-heirs-poster.jpg`), looping animation (`media/little-heirs.mp4`), fictional 2026 sustainability benchmark figures, and original copy prepared for HUMCOM1.
