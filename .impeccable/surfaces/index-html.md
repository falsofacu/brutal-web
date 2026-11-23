---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Surface: Home (index.html)

Scope: single-page marketing site for ÚNICO, a Montevideo social-media agency. Visitor mode: **Persuade**.

Audience: an emprendimiento owner deciding whether to hand their Instagram to an outside agency. Job: judge craft and trust fast, then start a WhatsApp/email conversation. Proof on hand: named real clients (Yipio, Matu Venao, Delipop) with real follower counts and real reels; no testimonials, metrics, or pricing exist yet. Constraint: made-to-measure positioning must survive in every services mention; no fabricated proof.

## Direction contract

**THESIS:** The agency's own site proves "made-to-measure" the way a tailor's shopfront proves it — not with a hero banner claiming customization, but by showing three visibly different clients (comedian, touring comic, event-popcorn brand) each getting a different service cut, refusing the generic agency page where every client gets the same three stock cards.

**OWN-WORLD:** Near-black ground (`#0A0A0B`), warm paper white (`#F5F5F7`) for type and rules, zero accent hue — the only color permitted on the page is the color already inside a client's own photo or video. Condensed heavy grotesk (Archivo, narrow axis) for display numerals and headlines set tight and huge; Bodoni Moda italic (a Didone, chosen over the now-ubiquitous Instrument Serif the detector flagged as overused) for the one human, editorial voice-over line per section; Inter for running copy only, never as a display voice. Hairline 1px borders at 14% white, never a drop shadow, never a gradient. This is the Billion Dollar Boy page's own grammar (stacked condensed headline, marquee of client names, side-rail work cards, big-number stat), quoted, with its cornflower-blue field and loading-splash animation removed.

**STORY:** Visitor lands, reads "Tu marca es única y nosotros lo sabemos" as a claim about them, not the agency; the client marquee proves the agency already serves people like them; the three work cards each show a different service emphasis (Redes+Web vs. Web-only) with real numbers, not icons; the services menu lets the visitor see that hiring is à la carte before any pricing talk; the page ends at one unmistakable WhatsApp/email action.

**FIRST VIEWPORT:** Full-bleed black. Left-aligned four-line stacked condensed headline running close to the full measure, "lo sabemos" rendered as outline/stroke-only type against the black (the one "signature" move inspired by BDB's own stroke treatment). Directly below the headline, two-column foot at desktop (stacks on mobile): left a single serif-italic promise line, right a small meta row (location, channels). No button in the first viewport — the first conversion opportunity is the sticky nav's "Hablemos" pill, always visible, never the hero's job here.

**FORM:** seed: none (pinned). Pinned verbatim by the user across two messages: "I LOVE Billion Dollar Boy's page, let's go with that. Don't like the intro animation. But I do like the rest of the page," combined with the earlier brief, "quiero algo super sobrio y moderno, negro predominante con highlights blancos... lo haría incluso más moderno, acercandonos más a apple que a cualquier otra cosa." No roll was run: both the world (Billion Dollar Boy's structure minus its intro animation) and the rendition register (Apple-adjacent restraint, monochrome) are named in the user's own words, leaving nothing in steps 1–3 to derive.

**FINISH:** unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance.

## Build path

Code-led. No image-generation tool is available in this environment (no harness-native image tool, no API fallback reported by `impeccable context`), so there is no comp toggle and no choice to record; stated here rather than asked, per new-work.md.

## Unresolved decisions

- Real WhatsApp number, email, and Instagram handle are still placeholders; swap-in point is the `#c-wa`, `#c-mail` spans and the `@unico.uy` text in the contact section.
- Reel video files for Yipio/Matu Venao are not supplied; cards and the reels strip must degrade to an honest designed placeholder that still links out to the real Instagram reel, never a broken embed.
