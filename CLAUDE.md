# Wedding by Luxury Travel website (timeforwedding.com)

Static website built with Astro, rebuilt from the old ASP.NET + Umbraco site (timeforwedding.premiumasp.net) with every fix from the design review. English only. Hosted as a static site on Cloudflare Workers; there is no server or database.

## Working with the owner

- The owner is a designer who knows Figma and is not a developer, and is learning web design. Reply in Greek, in plain language, and explain technical steps briefly.
- Every change appears on the live site after it is merged into `main`, so work on a branch and let the owner review before merging.

## Where things are

- `src/data/site.ts`: phone, email, address, menu, the main call to action ("Plan Your Wedding"), social links (empty until the real ones are known), `formEndpoint`, `hideFromSearch`.
- `src/data/*.json`: all content, extracted from the old site. `couples.json` (portfolio galleries), `venues.json`, `destinations.json`, `services.json`, `ceremonies.json` (Civil / Symbolic / Church / Proposal pages), `dest_ceremony.json` (e.g. Symbolic Wedding in Crete), `blog.json`, `seo.json` (titles and descriptions of the old pages).
- `src/lib/content.ts`: helpers that read and connect the data (ceremony keys keep the old URL words: `official` = civil, `orthodox` = church).
- `src/pages/en/`: one template per page type. Addresses are exactly the old ones, without a trailing slash (`build.format: 'file'`, `trailingSlash: 'never'`).
- `public/_redirects`: old addresses that now lead elsewhere (`/`, `/en/wedding/request`, `/en/wedding/couples`, `/en/wedding/places`).
- The site is hidden from search engines for now: `hideFromSearch: true` adds a `noindex` meta tag, and `public/_headers` adds `X-Robots-Tag: noindex`. To launch, set it to `false` and delete that block of `public/_headers`. Do not use a robots.txt `Disallow` for this.

## Photos

- Originals (max 2400 px, or 2000 px for the couples' photos) live in `photos/`, which is git-ignored because it is large. `npm run images` (scripts/optimize-images.mjs) writes WebP versions in 480/960/1600 px (+2000 px for full-width folders) to `public/img/` and their sizes to `src/data/images.json`.
- Always show photos with `src/components/Img.astro` (`name` = path in photos/ without extension) and give a real `sizes`.
- `scripts/image-sources.json` maps every photo name to its address on the old site.

## Design rules from the review (keep them)

- One radius for all buttons and form fields: `--radius-btn: 3px`.
- Body text 16px; small text 13px (the design system guide). Menu items weight 400 with generous spacing.
- H1 with the page keyword above the fold on every page.
- Text never sits on faces: on phones text goes on a solid card below the photo.
- Sliders and tabs with changing text keep a fixed height (stack all texts in one grid cell).
- No accordions for normal content; FAQ lists are fine, with one answer open at a time.
- Don't repeat a section with the same design on several pages; each page should add information.
- Footer dark (`--ink`) with white text. Icons in brand colours, never orange.
- The euro sign goes before the amount (€1,500).
- Check new layouts at 1440 px and 390 px wide; nothing may scroll sideways on a phone.

## Design system (the owner's guide, version3 onward)

The guide «Wedding by Luxury Travel» (https://claude.ai/artifact/Tj223C77abSMdbsrkRkF6g) is the source for colours and type on every page; its rules are at the end of `src/styles/global.css`.

- Colours: paper #fffaf6 (cards), cream #f9eee8 (page), sand #f5e5d9 (alternate sections), peach #ecc4a7 (decoration only: active tab, lines), terracotta #b05d41 (icons, arrows, button borders and fills, lines; no longer for text), brick #a65033 (`--brick`, used as `--text-accent` and `--brown-text`: every text that was terracotta, i.e. STIX titles, kickers, menu, links, map names, button labels, and every "1 / n" count; Dec 2026), except the footer, which keeps its colours, ink #1a1a1a (all Open Sans text), white (on photos). No grey text and no shadows.
- STIX Two Text (titles, never bold, Medium at most): Big Title Regular 64 (hero), H1 Medium 48, card title Medium 32, in-section title Medium 24. Every STIX text in brick #a65033 (white on photos).
- Open Sans: subtitle Regular 20, body Regular 16/1.3 (line spacing 1.3, `--lh-body`), small Regular 13, kicker Regular 13 uppercase 0.18em, button Medium 500 13 uppercase (padding 8px / 20px), arrow link Medium 500 13 uppercase (no frame), card title on a photo SemiBold 16 uppercase, menu Regular 13 uppercase in brick, map label Regular 13 uppercase in brick, also on hover.
- Type scale (Impeccable typeset, Dec 2026), desktop / phone: Big Title 64/40, H1 48/32, H2 32/26 (one style for every section and card title: h2-title and h3-card merged; only the page's H1 is 48/32, Dec 2026), in-section title 24/22, signature STIX Regular 18 (Irina's name and role), subtitle 20/18, body 16, small 13, kicker 13; destination names on the panels Open Sans Light 300 51/32 (the only Light). Sizes in between grow with the screen (clamp, block "Typeset" at the end of global.css). Title line spacing 1.15 from 32px up, 1.25 at 24px. No other sizes; no inline font-size in templates.
- Spacing scale (Impeccable layout, Dec 2026): 4 · 8 · 12 · 16 · 24 · 32 · 48 · 64 · 80 (`--sp-1` … `--sp-9`), plus button padding 20 and page gutter 40/20. Roles, desktop / phone: section 80/48; tight sections and the second of two same-ground sections 48/32; kicker → title 12; title → subtitle or text 12/8; section title block → content and content → closing button 48/32 (`.section-cta`); paragraph → paragraph 16; photo → title in a card 16; text → link or button in a card 24/16 (`.card-cta`); small card padding 24; large card padding 48/24; gap between cards 24; between columns 48/32. Block "Layout" at the end of global.css (prefixed `#main`). No inline margins or paddings in templates.
- Reading measure: text columns at most 600px (about 70 characters a line). Titles `text-wrap: balance`, text `text-wrap: pretty`. No Bold 700 (not loaded): strong is SemiBold 600.
- No italic anywhere, with one exception: the testimonial quotes on the homepage (STIX Two Text Italic 400, brick). Normal letter spacing except the kicker.
- Layout width: page content and the menu bar are 1240px wide (`main .container`); only narrow text blocks (`.container--narrow`, 780px) and the contact form are narrower.
- Footer: two blocks (logo | address, phone, email and the Plan Your Wedding button), together in the optical centre of the page. No slogan and no email field. The bottom line (©, FAQ · Contact) has the Irina card's width.

## Commands

- `npm install`, then `npm run dev` for a local preview at http://localhost:4321/en
- `npm run build` writes the finished site to `dist/`

## Hosting

Cloudflare Workers with static assets, configured in `wrangler.jsonc` (no Worker code, no adapter, `html_handling: drop-trailing-slash`). Cloudflare builds with `npm run build` and deploys with `npx wrangler deploy` on every push to `main`; other branches get preview URLs through `npx wrangler preview` (needs the `previews` block). The `name` in `wrangler.jsonc` (`time-for-wedding`) should match the Worker name in the Cloudflare dashboard.

## Content from the old CMS that still needs the owner

- The four "Planning" answers on every ceremony page are the same placeholder text (about symbolic ceremonies).
- Some destination texts on the ceremony pages talk about another topic (e.g. Civil Wedding in Mykonos talks about yachts, Civil Wedding in Corfu about church weddings).
- Blog articles are one paragraph each; two are about Heckfield Place (a UK venue) and two have the same text ("How to Write a Wedding" / "Writing Your Wedding").
- Some couples have placeholder names ("15.9.2018", "27.09.2017 -flile 2019", "Last wedding 2016"); "Anna and Denis" has only a logo as photo.
- Skopelos uses the Zakynthos map and photo; Cyprus has no text, venues or map.
- Testimonials (Emma & James, Sophie & Michael, Anna & David) look like sample texts.
