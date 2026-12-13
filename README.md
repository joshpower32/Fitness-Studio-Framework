# PULSE Athletic Club — Fitness Studio Framework

A **premium, "expensive-looking"** gym / HIIT / yoga studio template: three.js particle-wave hero, scroll reveals, 3D tilt cards, animated counters, a **filterable weekly class schedule**, membership pricing, and a free-trial lead form. Pure HTML/CSS/JS — no build step, hosts free on GitHub Pages or Netlify.

Near-black + volt-lime athletic aesthetic with big display type (Archivo Black via Google Fonts). Works for gyms, HIIT boxes, CrossFit-style clubs, yoga & pilates studios, and personal trainers.

> This is the first framework built on the **PowerStudio premium playbook** — see
> `PowerStudio/Playbooks/Expensive-Website-Playbook.md` for the repeatable method,
> and `fx.js` in this folder for the reusable effects library.

## Features

- **three.js hero** — volt particle wave with cursor parallax (`three-scene.js`, CDN-loaded, self-hosted look, no Spline watermark). Falls back to a static gradient if WebGL/CDN is unavailable or the visitor prefers reduced motion.
- **fx.js effects library** — scroll reveals with stagger, animated stat counters, 3D tilt cards with glare, magnetic buttons, parallax facility strip, marquee, header scroll state. All opt-in `data-` attributes, all reduced-motion safe.
- **Weekly schedule** — day tabs (Mon–Sun) + discipline filters (Strength / HIIT / Yoga / Spin), driven by one `SCHEDULE` array in `app.js`.
- **Programs** — four tilt cards with photo, tag, and description (`PROGRAMS` array).
- **Coaches** — profile cards with portraits (`COACHES` array).
- **Membership pricing** — three tiers with featured highlight (`PRICING` array).
- **Free-trial form** — interest + preferred time, wired to Web3Forms (`🔔 NEW TRIAL REQUEST`), honeypot, mailto fallback.
- **Visit section** — staffed hours, location, contact, Google Map with styled address fallback.
- **ExerciseGym JSON-LD**, mobile responsive, ARIA-labelled, keyboard friendly.

## Personalising for a client

1. **Brand & colours** — edit `:root` tokens in `styles.css` (`--brand` volt can become any accent; keep the near-black base for the premium look).
2. **Business info** — name, hours, address, phone, JSON-LD, and map `q=` address in `index.html`.
3. **Schedule** — edit the `SCHEDULE` array in `app.js`. Day tabs and filters render automatically.
4. **Programs / Coaches / Pricing / Reviews** — each is one array in `app.js`.
5. **Photos** — pinned Pexels shots in the `PEXELS_PHOTOS` map; swap for real photos from the client's shoot (a gym shoot sells this site).
6. **Fonts** — Archivo Black/Archivo from Google Fonts; swap the `<link>` and `--font-head`/`--font-body` tokens to re-voice the brand.

## Local preview

```bash
python3 -m http.server 5610   # then open http://localhost:5610
```

## Lead delivery

1. Get a FREE key at [web3forms.com](https://web3forms.com) using the **client's email**.
2. Paste it into `CONFIG.web3formsKey` in `app.js`.
3. Set `CONFIG.ownerEmail`, `CONFIG.businessName`, and `CONFIG.phone`.
4. Test from the live site and confirm the `🔔 NEW TRIAL REQUEST` email arrives.

Free tier = 250 submissions/month per key. **Fallback:** with no key set, the form opens the visitor's email app (mailto) so no lead is lost.

## Performance notes

- three.js (~600 KB) loads as a deferred ES module from jsdelivr — the page renders fully before it arrives, and browsers cache it across visits.
- The scene pauses when scrolled out of view or the tab is hidden; particle count drops on small screens; device-pixel-ratio is capped at 2.
- `prefers-reduced-motion` disables the scene, reveals, tilt, magnetic, parallax, and marquee — the site is fully usable without any of them.

## Hosting

1. Push to GitHub (free demo).
2. Deploy to **Netlify** or **Cloudflare Pages** (both free, custom domain support).
3. Point custom domain nameservers to Netlify/Cloudflare.

## Selling this template

This is the **premium tier** demo — position it against $5–10k agency builds. The 3D hero and micro-interactions are what clients point at when they say "expensive." Sells to gyms, studios, and trainers as-is; the same `fx.js` + hero recipe can premium-ify any other PowerStudio framework (see the playbook).

## Legal pages, consent & accessibility (PowerStudio compliance kit)

Settings live in `site.json`. After editing it, rebuild the legal pages:

```bash
python3 ../_compliance-kit/build.py .
```

- **Pages:** `privacy.html`, `terms.html`, `cookies.html`, `accessibility.html`, all linked in the footer with a **Cookie settings** button.
- **Cookie consent:** an opt-in banner where "Reject" is as prominent as "Accept", plus a preferences dialog (`consent.js`).
- **Forms:** every form has a required, unticked privacy-consent checkbox (added by `form-consent.js`), plus a separate, unticked marketing opt-in (CASL). Each submission email includes the consent and its timestamp, which is your record of consent.
- **Map:** the Google Map only loads after consent. Until then there's a "Load the map" placeholder with an "Open in Google Maps" link.
- **Motion:** a "Pause motion" button stops the 3D hero, the marquee and looping video (WCAG 2.2.2). Motion starts paused if the visitor has reduced motion turned on.
- **three.js** is self-hosted in `vendor/` instead of loaded from a CDN.
- **Fonts** are self-hosted (`fonts.css`, `assets/fonts/`), so the site makes no Google requests.
- **Modals and drawers** (`dialog-a11y.js`): focus moves in when they open, Tab stays inside, Esc closes them, focus returns to where you were, and the page behind can't be reached.
- **Accessibility:** passes an automated axe scan (WCAG 2.2 AA + best practices) with 0 violations, on desktop and mobile, on the home page and every legal page.

**Before going live:** the client must read and approve every policy (they're plain-language templates, not legal advice). Replace the placeholder business details and any sample testimonials. Set `"demo"` correctly in `site.json`, then rebuild.
