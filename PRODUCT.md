# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Couples from abroad (for example the UK, the rest of Europe and the US) who want to get married in Greece and are planning from home, often a year or more ahead. They do not know the islands, the paperwork or the suppliers, and they need to trust a planner they have never met. Couples in Greece and partner agencies are not the audience this site is built for.

## Product Purpose

timeforwedding.com is the website of Wedding by Luxury Travel, a wedding planner for destination weddings in Greece. It helps a couple understand what a wedding in Greece involves (ceremony types, destinations, venues, services), see real weddings the team has planned, and then ask for a proposal.

Success: the couple sends the wedding request form ("Plan Your Wedding"). Contacting Irina by email or phone and browsing weddings and venues are supporting steps on the way there.

## Positioning

- One team for the whole trip: the wedding, the guests' stay, transfers and experiences are planned together, because Wedding by Luxury Travel is the wedding team of Luxury Travel DMC (a destination management company, member of Beleon Group) and works directly with more than 1,000 hotels across Greece.
- Experience: planning weddings in Greece since 2008, with more than 20 years in Greek hospitality.
- Local teams and trusted partners in every destination it covers.
- Price level: mid to high. Not positioned as a budget service, and not only for luxury weddings.

## Operating Context

The couple usually compares several planners and destinations online, reads about legal requirements and costs, looks at real weddings and venues, and then fills in the request form with the destination, ceremony type, date and guest count they have in mind. The team replies within two working days and sends a wedding package as a starting point, then tailors it (see the "How We Plan Your Wedding" steps on /en/wedding).

## Capabilities and Constraints

- Ceremonies: civil, symbolic and church (Orthodox) weddings, and wedding proposals. In the code: `official` = civil, `orthodox` = church.
- Destinations: Santorini, Mykonos, Crete, Athens, Halkidiki, Corfu, Rhodes, Peloponnese, Skopelos, Thessaloniki (Cyprus has no content yet).
- Services: accommodation, transport, concierge, tours, yacht charters, photography and video, make-up, banquets, decoration and more (src/data/services.json).
- English only. Static Astro site on Cloudflare Workers, no server or database; the request form posts to `formEndpoint` in src/data/site.ts (not set up yet).
- Old page addresses must keep working (same URLs, or redirects in public/_redirects).
- Hidden from search engines until launch (`hideFromSearch`).
- Every layout is checked at 1440px and 390px; nothing may scroll sideways on a phone.

## Brand Commitments

- Name: Wedding by Luxury Travel (domain timeforwedding.com). Logo: the W with a heart.
- Irina Rud, the wedding designer, is the person couples talk to; she appears in the "Ready to plan your wedding in Greece?" card at the end of the pages.
- Voice: warm, calm and personal; it speaks to the couple as "you" and the team as "we" (Irina as "I" in her card). No hard selling.
- Colours, type and layout follow the owner's design system guide «Wedding by Luxury Travel» (https://claude.ai/artifact/Tj223C77abSMdbsrkRkF6g) and the design rules in CLAUDE.md. They are binding.

## Evidence on Hand

- Real weddings: 54 couples with photo galleries (src/data/couples.json), 52 with six or more photos. A few still have placeholder names ("15.9.2018", "27.09.2017 -flile 2019", "Last wedding 2016"), and "Anna and Denis" has only a logo.
- Real venues with photos and essentials (src/data/venues.json), mostly in Crete.
- Facts that can be stated: since 2008, 20+ years in Greek hospitality, 1,000+ partner hotels, 10 destinations, reply within two working days.
- Not real yet, never present as real: the three homepage testimonials (Emma & James, Sophie & Michael, Anna & David) are sample texts; blog articles are one-paragraph placeholders; the four "Planning" answers on the ceremony pages are the same placeholder text; some destination texts on the ceremony pages are about another topic. No prices, reviews, awards or press to show yet.

## Product Principles

1. Trust before persuasion: show real weddings, real places and a real person (Irina) rather than claims.
2. Make Greece easy to understand: ceremony type, destination, venue and paperwork explained simply, so a couple abroad feels it is manageable.
3. Every page leads gently to the request form; nothing pushes.
4. One team, one trip: present the wedding together with the stay, transfers and experiences.
5. Never invent facts, prices, testimonials or reviews; placeholders stay marked until the owner sends real content.

## Accessibility & Inclusion

No formal standard chosen yet (open decision). Current rules: body text at least 16px and small text 13px, no text over faces on phones, no horizontal scrolling on phones, every page usable at 390px.
