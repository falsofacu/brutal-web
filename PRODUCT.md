# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

static HTML/CSS (no framework; single `index.html`, vanilla CSS and JS). Established by the existing codebase, not asked separately.

## Users

Two audiences:

1. **Prospective clients:** owners of small and mid-size emprendimientos (independent businesses, creators, local brands) in Uruguay who need Instagram/TikTok presence but lack the time, team, or skill to produce content themselves. They are evaluating whether to trust an outside agency with their brand's voice and are comparing against freelancers and other local social-media agencies.
2. **The agency's own team:** the people who will use this site as their sales instrument when reaching out to or pitching new emprendimientos.

## Product Purpose

ÚNICO is a social-media agency (Montevideo, Uruguay) that gets emprendimientos more clients through Instagram. The site's job is to convert a visiting prospect into a conversation (WhatsApp/email), by proving the agency's craft and credibility through real client work rather than claims.

## Positioning

Two claims the agency committed to in conversation, which a generic "social media agency" competitor could not truthfully copy:

- **Made-to-measure, not fixed packages.** The agency does not sell one bundled plan; it builds a service mix (ideas, filming, editing, graphic packages, publishing, community management, reporting) matched to what each client is actually missing. Explicitly confirmed: "no necesariamente hacemos TODO, sino que hacemos lo que el cliente necesite."
- **Real, named client work, not a portfolio of generic mockups.** The home page shows actual current clients (a 675K-follower comedian, a touring stand-up comedian, an event-popcorn brand) with real follower counts and real reels, not illustrative dummy cases.

## Operating Context

- Primary channel: Instagram (reels, stories, posts); secondary: TikTok.
- Monthly-cadence workflow confirmed by the user: a repeating cycle of plan → shoot → edit → publish/measure, adjusted per client rather than fixed.
- Client approval step: content is shown to the client before it goes out.
- The agency already works with several clients and wants this site to make that roster and relationship visible, not just describe services abstractly.

## Capabilities and Constraints

- Confirmed services: ideamos (strategy/scripts), grabamos (filming), editamos (vertical/native edit, including editing footage the client shoots themselves), diseñamos (graphic packages — visual identity for social, post/story templates, highlight covers, launch/event pieces), publicamos (calendar + scheduling), respondemos (community management, DM/comment response, lead hand-off to the client's own WhatsApp), medimos (monthly reporting).
- Services are modular: a client may hire one, several, or all of them.
- The artifact tool's publish environment (used for internal preview) cannot embed Instagram; actual client reels must ship as self-hosted video files, not iframes.
- Technical constraint carried over from the incumbent build: page must not scroll horizontally on phone width, must declare UTF-8 explicitly (prior bug: missing charset meta caused mojibake), and the real `index.html` on GitHub needs full `<!doctype html><html><head><body>` structure (not just an Artifact-style fragment) since it is also meant to run outside Claude's Artifact runtime (e.g., GitHub Pages).
- **Open/placeholder, not yet confirmed by the client:** WhatsApp number, email address, and Instagram handle are placeholders (`+598 99 000 000`, `hola@unico.uy`, `@unico.uy`). Reel video files for Yipio and Matu Venao are not yet supplied; the site currently links out to the real Instagram reels instead of hosting video. Do not invent real contact details or fabricate view counts beyond what was read from the public profiles in November 2026.

## Brand Commitments

- **Name:** ÚNICO (previously tried and rejected: "PLANO"). Confirmed directly by the user.
- **Tagline (hero headline), confirmed verbatim by the user:** "Tu marca es única y nosotros lo sabemos."
- **Hero subhead, confirmed verbatim by the user (final iteration after two rounds of feedback):** "Nos ocupamos de tus redes para que puedas concentrarte en tus clientes."
- **Tone:** confident, calm, non-comedic, non-gimmicky. The user explicitly rejected copy that read as too informal/jokey (an earlier subhead was flagged as "suena muy poco profesional" and rewritten). Avoid the pun-heavy, dog-metaphor voice of the Terrier reference (terrier.com.uy) — ÚNICO is deliberately more sober and professional than that reference.
- **Visual reference, explicitly approved by the user:** billiondollarboy.com's page structure and tone ("I LOVE Billion Dollar Boy's page, let's go with that") — EXCEPT its intro loading animation, which the user explicitly disliked and asked to drop.
- **Visual direction, explicitly requested:** predominantly black with white highlights; "super sobrio y moderno" (very sober and modern); closer to Apple's aesthetic than to any other reference ("acercandonos más a apple que a cualquier otra cosa"); monochrome, no accent color — the only color on the page should come from client content/photos, not from the agency's own palette.
- **Existing clients to feature by name, with links:**
  - **Yipio** (@yipio) — comedian/creator, ~675K Instagram followers. Site: yipio.com.uy.
  - **Matu Venao** (@matuvenao) — stand-up comedian, ~168K Instagram followers, "Ranga" 2026 tour. Site: matuvenao.com.
  - **Delipop** (@delipopuyoficial) — corporate/event popcorn brand, Montevideo. Site: delipop.com.uy (link to the site only; no Instagram embed requested for this client).

## Evidence on Hand

- Real follower counts and bios pulled from the clients' public Instagram profiles, November 2026 (Yipio ~675K, Matu Venao ~168K; both subject to change and should be labeled "según Instagram, [month/year]" rather than stated as permanent facts).
- Six real Yipio/Matu Venao reel URLs identified and already linked from the incumbent build (listed in the current `index.html`); the underlying video files themselves are not yet on hand — this is a known gap, not a thing to fabricate.
- No testimonials, case-study metrics (e.g., "+38% inquiries"), pricing, or press mentions exist yet. Do not invent any of these; the site must work with real name/logo/reel proof only until testimonials or metrics are supplied.

## Product Principles

1. **Show, don't claim.** Every proof point on the page must trace to a real, named client and a real number or real reel — never an invented testimonial, case-study stat, or stock client logo.
2. **Tailored, not templated.** Every mention of "what we do" must preserve the made-to-measure framing (client picks services; agency does not force a bundle) — this is a conversion differentiator, not decoration.
3. **Apple-adjacent restraint over agency-generic energy.** Black-dominant, white-highlight, no accent color, generous negative space, large confident type. Reject the loud/colorful/pun-heavy social-agency genre (Born Social, Social Chain, Terrier) that the user explicitly ruled out.
4. **Borrow structure, not identity, from Billion Dollar Boy.** The page's section rhythm (hero → client marquee → statement → work cases → capabilities menu → method → contact) is validated and should carry over; BDB's color (cornflower blue) and intro-loading animation should not.
5. **Never block on missing assets.** Where real reel video or final contact details are absent, the page must degrade to an honest, well-designed placeholder (not a broken embed, not fabricated data) that is trivial to swap once the client supplies the real asset.

## Accessibility & Inclusion

No product-specific accessibility requirement was established beyond ordinary web standards (keyboard operability of the existing services tab-panel, visible focus states, `prefers-reduced-motion` support) already present in the incumbent build. Carry these forward; no stricter standard was requested.
