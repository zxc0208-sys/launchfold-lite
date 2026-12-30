# LaunchFold Lite — zero-build micro-SaaS landing page

A complete, production-ready landing page in **one HTML file**: HTML + Tailwind CSS v4 (CDN) + vanilla JavaScript.
No npm, no build step, no framework. Open it, change the words, ship it.

[![Preview of the LaunchFold Lite landing page](preview.png)](preview.png)

**Live demo:** https://zxc0208-sys.github.io/launchfold-lite/

---

## What's inside

| File | Purpose |
|------|---------|
| `index.html` | The whole landing page — markup, tokens, styles and JavaScript in one file |
| `LICENSE` | MIT License — use it freely, including commercially |
| `README.md` | This file |

**Sections included**

- Responsive navbar with a mobile menu
- Hero with an **interactive preview card** (3 switchable tabs: changelog widget / email digest / Slack post)
- Logo strip + social proof
- **Bento feature grid** (5 cards, mixed spans)
- 3-step "how it works"
- **3-tier pricing** with a working **monthly / yearly toggle** (20% saving, prices recalculated in JS)
- Testimonial
- **FAQ accordion** (6 questions, animated)
- **Sticky CTA bar** that appears after you scroll past the hero
- Footer with 4 columns
- **Dark / light theme toggle** — remembers the visitor's choice in `localStorage`

---

## Quick start

1. Download or clone this repository.
2. Double-click `index.html` — it opens in your browser.
3. Edit the text in `index.html` with any editor (VS Code, Notepad, TextEdit…).
4. Upload it anywhere static (GitHub Pages, Netlify, Vercel, Cloudflare Pages).

```bash
git clone https://github.com/zxc0208-sys/launchfold-lite.git
cd launchfold-lite
# open index.html in your browser — that's it
```

### Rebrand in 10 seconds

At the top of `index.html` there is one block of CSS variables:

```css
:root {
  --lf-brand:        #7c3aed;   /* buttons, links, highlights */
  --lf-brand-strong: #6d28d9;   /* hover / pressed            */
  --lf-accent:       #fbbf24;   /* small pops of colour       */
  --lf-night:        #0b0a1a;   /* dark-mode background       */
  ...
}
```

Change the hex values, save, refresh. The whole page — buttons, gradients, the preview card, the pricing highlight — follows.

### Deploy free

**GitHub Pages** — push this repo, then *Settings → Pages → Deploy from a branch → main → / (root)*. You get `https://<user>.github.io/launchfold-lite/`.
**Netlify** — drag the folder onto app.netlify.com → *Deploy manually*.
**Vercel** — import the repo, framework preset *Other*, no build command.

---

## Lite vs Pro

This free page is a real, complete landing page. **LaunchFold Pro ($19)** is the full kit: seven more layouts, each built for a different kind of product.

| | **Lite (free)** | **Pro ($19)** |
|---|---|---|
| Pages | 1 | **8 distinct layouts** |
| Layouts | Micro-SaaS landing | SaaS launch · AI waitlist · API/dev tool · maker store · course/webinar · mobile app · agency portfolio · pricing matrix + changelog |
| Interactive JS | Theme toggle, tabs, pricing toggle, FAQ accordion, sticky CTA, mobile menu | All of that **plus**: live countdown timer, email capture + referral mock, copy-to-clipboard code tabs (curl / JS / Python / Go), product filter + cart counter, curriculum accordion + seat selector, clickable phone-mockup habit ring, case-study drawer, seat slider, filterable changelog |
| Shared design tokens | Inline, one file | `assets/tokens.css` — rebrand all 8 pages from one file |
| Docs | This README | `START-HERE.md` (rebrand, deploy, Gumroad overlay, troubleshooting) |
| Licence | MIT | Commercial licence — unlimited personal + client projects |
| Price | Free | **$19 one-time** |

**Get LaunchFold Pro →** https://zxcube57.gumroad.com/l/launchfold-pro

---

## Tech notes

- **Tailwind CSS v4** is loaded from its official browser build: `https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4`. It compiles the classes in the page at load time — so there is nothing to build. (For production sites with strict performance budgets you can swap in a compiled Tailwind stylesheet later; the class names stay the same.)
- **Fonts:** Plus Jakarta Sans, Inter and JetBrains Mono from Google Fonts.
- **Dark mode** is class-based (`<html class="dark">`) via `@custom-variant dark (&:where(.dark, .dark *));` in the `@theme` block.
- **No tracking, no cookies.** The only thing stored is the theme choice in `localStorage` (`kite-theme`).
- All demo content (Kite, the numbers, the testimonial, the pricing) is fictional placeholder text. Replace it before publishing.

---

## Licence

MIT — see [LICENSE](LICENSE). Use it for personal or commercial projects, modify it, ship it. Attribution appreciated but not required.
