---
name: ÚNICO Agencia
description: A monochrome, Apple-adjacent agency shopfront that proves "a medida" through three visibly different client cuts.
colors:
  paper: "#F5F5F7"
  ink: "#0A0A0B"
  ink-2: "#131315"
  mute: "#8C8C92"
  mute-dark: "#5E5E64"
  line: "rgba(245,245,247,.14)"
  line-strong: "rgba(245,245,247,.34)"
typography:
  display:
    fontFamily: "Archivo, Arial Narrow, sans-serif"
    fontStretch: "62%"
    fontWeight: 800
    lineHeight: 0.88
    letterSpacing: "-.03em"
    textTransform: "uppercase"
  editorial:
    fontFamily: "Bodoni Moda, Times New Roman, Georgia, serif"
    fontWeight: 400
    letterSpacing: "-.015em"
  body:
    fontFamily: "Inter, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif"
    fontWeight: 400
    lineHeight: 1.55
rounded:
  none: "0px"
  md: "16px"
  pill: "999px"
  circle: "50%"
spacing:
  section: "clamp(56px, 10vw, 160px)"
  gutter-mobile: "16px"
  gutter-desktop: "40px"
  container: "1440px"
components:
  button-primary:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.pill}"
    padding: "10px 18px"
  tag-chip:
    backgroundColor: "transparent"
    textColor: "{colors.mute}"
    rounded: "{rounded.pill}"
    padding: "3px 10px"
  tab-selected:
    textColor: "{colors.ink}"
    typography: "{typography.display}"
  tab-unselected:
    textColor: "{colors.mute-dark}"
    typography: "{typography.display}"
---

# Design System: ÚNICO Agencia

## Overview

**Creative North Star: "The Tailor's Shopfront"**

ÚNICO's own page proves "a medida" (made-to-measure) the way a tailor's shopfront does: not by claiming customization in a headline, but by putting three visibly different clients — a 675K-follower comedian, a touring stand-up act, an events brand with no follower count at all — through three visibly different cuts of the same system. The page is quoted structurally from Billion Dollar Boy (stacked condensed headline, client-name marquee, side-rail work cards, big tabular-figure stat), with BDB's cornflower-blue field and intro-loading animation deliberately removed, rendered instead in an Apple-adjacent, monochrome-restrained register. There is exactly one hue family on the page: near-black and paper-white. No accent color exists in the agency's own palette — color is reserved entirely for client media (the reel thumbnails/video), which is the whole point: ÚNICO's restraint is what lets a client's own color read as content, not decoration.

The system is dark-first and single-theme by deliberate brand commitment (the agency's black identity), not a light/dark toggle. One panel — the services section — reverses the polarity to the paper-white ground; this is a named, intentional color-reversal panel, not a mode switch, and it is the only place ink text sits on a light field.

**Key Characteristics:**
- Monochrome-only: near-black ground, paper-white type, zero accent hue in the agency's own palette.
- Condensed, uppercase, ultra-tight-leading Archivo for every display/headline/numeral moment.
- Bodoni Moda (roman and italic) as the one editorial voice-over register, always paired with an Archivo headline nearby, never standing alone as a full italic hero.
- Hairline borders only; no drop shadows anywhere in the system.
- One signature typographic device (outline/stroke-only closing hero line) and one signature layout device (vertical ticker-rail + big stat beside a work case), both borrowed deliberately from the Billion Dollar Boy reference and static at rest.

## Colors

A true two-value monochrome: paper-white functions as the system's one "signal" color (selection states, the hero's permanent stroke, solid fills), near-black and its tonal steps carry everything else.

### Primary
- **Paper White** (`#F5F5F7`): the system's only "signal" value. Primary type on the dark ground, the fill color of the sticky-nav CTA pill and every solid button, the `::selection` background, the focus-ring color, the hero's permanent outline-stroke type, and the selected-tab fill color's *field* (it becomes the paper band's background in the services-section reversal).

### Neutral
- **Near-Black** (`#0A0A0B`): the page ground. Also the text color once a surface reverses to paper (focus-ring offset ring, selected-tab fill, nav CTA text).
- **Raised Ink** (`#131315`): background for raised dark surfaces — work-case posters, reel frames — one step lighter than the ground so hairline borders read against it.
- **Mid Gray** (`#8C8C92`): secondary/meta type on the dark ground (nav links at rest, section subheads, tags, captions, source-attribution lines).
- **Deep Gray** (`#5E5E64`): secondary type on the paper-white services band, and — doing double duty — the unselected-state fill for the services tab list.
- **Hairline** (`rgba(245,245,247,.14)`): the system's only border value, used at 1px on every divider, card edge, and section rule.
- **Hairline, Strong** (`rgba(245,245,247,.34)`): the hover-state border/scrollbar value — the same hairline device turned up, never a new color.

### Named Rules
**The No Agency Color Rule.** Nothing in ÚNICO's own chrome carries a hue. The only color anywhere on the page is color already inside a client's own photo or video; the agency's palette is strictly near-black, paper-white, and grayscale steps between them.

**The Functional Gradient Exception.** "No gradients" describes the agency's decorative palette, not every pixel on the page. Two gradients are load-bearing and native to the build, not decorative: a two-stop radial grain texture over each dark poster/frame (both stops are paper-white at low opacity, never a hue), and a bottom-anchored linear scrim (`transparent` to near-black) under text overlaid on reel thumbnails, there purely for legibility. Do not read "no gradients" as a ban on functional overlay/scrim gradients built from the system's own two tones; it bans only decorative, hue-carrying gradients.

## Typography

**Display Font:** Archivo (variable; `font-stretch: 62%`, `font-variation-settings: "wdth" 62`, weight 800), with Arial Narrow / sans-serif fallback
**Editorial Font:** Bodoni Moda (weight 400, roman and italic), with Times New Roman / Georgia fallback
**Body Font:** Inter (weights 400/500/600), with the system sans-serif stack as fallback

**Character:** A condensed, shouting, all-caps display voice (Archivo) carries every headline, numeral, and button label; Bodoni Moda is the one place the page exhales — a single human, editorial aside per section, in roman or italic, always placed beside an Archivo headline rather than replacing it. Inter is kept entirely out of the display register; it only ever speaks in a quiet, secondary voice.

### Hierarchy
- **Display** (800, `clamp(52px,10.4vw,164px)` down to `clamp(32px,4.4vw,92px)` depending on section, line-height .88–.92): hero headline, section titles ("Trabajos", "Cómo trabajamos"), the big tabular-figure stat in each work case, nav logo, button labels. Always uppercase, always tight-tracked (-.03em).
- **Editorial accent** (Bodoni Moda 400, roman or italic, sizes from 17px running copy up to `clamp(88px,15vw,232px)` for the "Hablemos" close): the hero subhead, intro statement, section sub-lines, work-case "what we did" captions, the services-panel kicker-replacement line, and the closing contact headline. Roman where it reads as a calm proposition; italic where it reads as a spoken aside (marquee connector text, em-emphasis within a headline, reel caption).
- **Body** (Inter 400/500/600, 14–17px, line-height 1.55–1.65, max 56–58ch): running paragraph copy, source-attribution captions, services-panel description and bullet list.
- **Label** (Inter 400/500, 12–15px, no case transform except where explicitly `text-transform: uppercase`): nav links, meta rows, tags, "copy" button labels, contact-row keys.

### Named Rules
**The No Kicker Rule.** No eyebrow or kicker label rides above any heading anywhere in the system (confirmed explicitly in the services section, where the heading itself — not a small label above it — carries the weight). A heading is never preceded by a small all-caps word naming its own section.

**The One Editorial Voice Rule.** Bodoni Moda is the system's only serif and its only italic register. It never appears as a full standalone hero statement; it always sits adjacent to, or nested inside, an Archivo-driven heading.

## Layout

Single max-width container (`--max: 1440px`) with fluid 16px (mobile) / 40px (≥900px) side gutters, respecting safe-area insets on both edges. Section rhythm is built entirely from `clamp()` vertical padding (roughly `clamp(56px,10vw,160px)` depending on section weight) rather than fixed steps — spacing breathes with viewport width instead of snapping between named sizes. Grids are mobile-first single column, expanding at section-specific breakpoints (640px, 720px, 820px, 900px, 960px, 1080px) into two- to four-column arrangements (work cases to 3-up at 720px, services to a 1.25fr/1fr pair at 960px, method's four "weeks" at 1080px). No grid uses more than 4 explicit columns.

## Elevation & Depth

Flat by design: zero `box-shadow` anywhere in the system. Depth is conveyed by exactly two devices — hairline borders (never shadows) that separate raised surfaces from the ground, and translucency/blur (the sticky nav's and the video-overlay badge's `backdrop-filter: blur()` over a semi-transparent near-black fill). A surface is "raised" by going one step lighter in the near-black ramp (`--ink` → `--ink-2`) and gaining a hairline edge, not by casting a shadow.

### Named Rules
**The No-Shadow Rule.** Nothing in this system casts a shadow. Separation between ground and raised surface is tonal (one step up the near-black ramp) plus a hairline border, never a drop shadow.

## Shapes

Two distinct corner languages, assigned by content type, not applied uniformly:
- **Sharp-edged, square-cornered:** work-case posters (4:5), their rail and face sub-regions — the "proof" surfaces stay geometric and unornamented.
- **Pill (`999px`):** every interactive chrome element — buttons, tags, the copy-to-clipboard control, the hero-meta dot, the services CTA.
- **16px rounded:** reel-frame thumbnails only (9:16) — the one place a moderate radius is used, distinguishing casual "reels" content from the squared-off "work case" proof surfaces.
- **Circle (`50%`):** the play-button affordance on reel thumbnails and the small location dot in the hero meta row.

Borders are hairline-only (1px, 14% white, 34% on hover) everywhere a stroke is used; there is no heavier border weight anywhere in the system.

## Components

### Buttons
- **Shape:** pill (999px radius), no exceptions.
- **Primary:** paper-white fill, near-black text, Archivo display typography (uppercase, 62% stretch, weight 800), 10px/18px padding.
- **Hover:** lifts 1px (`translateY(-1px)`), no color change, no shadow gained.
- There is no secondary/ghost button variant in the current build; every button-shaped control is the solid primary pill.

### Chips / Tags
- **Style:** transparent background, hairline border (14% white), mid-gray text, pill radius, 12px label type.
- **State:** tags are static labels (service categories on a work case); there is no selected/filter state for this component.

### Tabs (services menu — signature component)
- **Style:** unstyled buttons (`all:unset`) in a vertical stack, Archivo display typography at hero scale (`clamp(46px,7vw,106px)`), uppercase, tight-tracked.
- **Selected:** solid near-black fill (`--ink`) on the paper band.
- **Unselected:** solid mid-gray fill (`--mute-dark`, the same token used for secondary body text on paper) — this is a confirmed replacement for an earlier outline/stroke technique that failed accessibility and diacritic rendering; the system's rule going forward is solid two-state fill, never an outline/stroke text treatment for selection state.
- **Hover:** unselected buttons move to near-black on hover, same as selected — hover previews the selected look.
- **Focus:** 2px solid near-black outline, 4px offset.

### Work Cases (signature component)
- **Corner style:** sharp (no radius).
- **Background:** raised-ink (`--ink-2`), 1px hairline border, border strengthens to `--line-strong` on hover.
- **Structure:** a fixed 36px vertical ticker-text rail (paper-white field, near-black text, repeating client name, slow auto-scroll) sits beside a large "face" region holding a tabular-figure big stat (or a short word, when no follower count applies) and an italic Bodoni Moda caption underneath. This rail + stat-card pairing is deliberately borrowed from the Billion Dollar Boy reference and is the page's signature proof device for "a medida."
- **Media fallback:** each poster shows a designed static fallback (grain gradient + stat) until its video loads, then cross-fades to the real clip; a failed video load removes the `<video>` element outright rather than leaving a broken embed.
- **Aspect:** 4:5, cropped to fill.

### Reels (media strip)
- **Corner style:** 16px rounded — the one rounded-corner surface in the system, distinguishing "reel" content from squared "work case" proof.
- **Aspect:** 9:16.
- **Overlay:** a bottom-anchored linear gradient (transparent → near-black at 88% opacity) under a one-line caption, used strictly for text legibility over media, not for decoration.

### Hero (signature typographic device)
- The closing line of the hero headline ("lo sabemos") is rendered permanently as outline/stroke-only type (`-webkit-text-stroke`, transparent fill) against the solid-fill lines above it. This is a static effect at rest — an earlier animated version of this stroke was removed during finish review after it produced a visual bug, and the system's rule is that this device stays static, never animated.

### Marquee
- A continuously auto-scrolling client-name strip runs directly under the hero, alternating condensed Archivo client names with an italic Bodoni Moda connector phrase. Edge-masked (fades to transparent at both ends). Fully disables (no animation) under `prefers-reduced-motion`.

### Navigation
- Sticky, translucent near-black field (`backdrop-filter: blur`), hairline bottom border. Links are mid-gray at rest, paper-white on hover, no underline. The CTA is the only pill button in the header and is always visible — the hero itself carries no button; first conversion opportunity is this nav pill.

## Do's and Don'ts

### Do:
- **Do** keep the agency's own palette to near-black, paper-white, and grayscale steps between them; let color enter only through client photo/video content.
- **Do** use hairline borders (1px, 14% white at rest, 34% on hover) as the only stroke weight and the only depth cue besides tonal layering.
- **Do** pair any Bodoni Moda line with an adjacent Archivo heading; it is an accent voice, not a standalone display face.
- **Do** keep the hero's outline/stroke-only closing line static; it is a signature device, not an animation opportunity.
- **Do** use solid fill (not stroke/outline) for any two-state text selection convention — near-black for selected, mid/deep gray for unselected.

### Don't:
- **Don't** add a drop shadow anywhere; depth is tonal (near-black → raised-ink) plus hairline border only.
- **Don't** add an eyebrow or kicker label above a heading; the heading itself carries the weight.
- **Don't** read the "no gradients" convention as a ban on functional overlay gradients (grain texture, legibility scrims) built from the system's own two tones — it bans decorative, hue-carrying gradients only.
- **Don't** use a glyph icon font or an outline/stroke technique for text-selection state; both were tried and rejected (the latter for failing accessibility and diacritic rendering) in favor of solid fills and inline SVG icons.
- **Don't** apply the 16px rounded corner to work-case posters, or the sharp corner to reel frames; the two corner languages are assigned by content type and are not interchangeable.
