---
name: web-taste
description: Design taste rules for landing pages, product sites and app shells that must not look AI-generated or templated. Use before building any site or section (FACT / SUBJECT / SILHOUETTE), while building (tokens, part patterns, bans) and before showing it to anyone (rubric score, caps, measurements). Triggers - "build a landing page", "make this site look better", "this looks like AI slop", "design review", "redesign", "score this page".
---

# Web taste

A cheatsheet distilled from a multi-day design training: dozens of real product sites torn down section by section, practice variants built for every part, and full pages graded blind against the references. Every rule here comes from a frame that was opened, built and scored.

## 0. What good looks like
1. One subject you remember, about half the screen, whose shape says what the product DOES to something.
2. One material runs through everything (hero, diagrams, dividers, footer, app).
3. Every section has its own silhouette because its content asks for it.
4. Small text carries facts: source, time, limit, refusal. Nothing decorates.
5. Win by having NO weak part. Good reference sites top out around 8.5/10 because each has one part at 7; remove the minimums.

## 1. Order of work (per section)
Fact it must prove > drawing of that fact > layout > type > accent > motion > phone redraw.
Write 3 lines before building: **FACT / SUBJECT / SILHOUETTE** (and how it differs from the sections above and below). Starting from layout gives cards, and cards are slop.

When you have a reference site: follow its section ORDER, never its words. Read every headline you write against the reference's text.

## 2. Tokens
- Ground: tinted near-black (#060708-#0B0C10) or ONE tinted paper (#F3F1EA class). Never #000, never flat for the whole page: base + one material or data field tied to the product. No nebula, no blobs. Light has a drawn source.
- Ink alpha .96 / .68 / .46 (.46 only for labels >= 12px, check 4.5:1). Lines .08 / .14 / .24.
- Accent: write its job in 4 words, keep it <= 5% of pixels. Red/green only for side or state, and it must match the sign.
- Type: H1 64-104px, line-height .88-1.05, tracking -.02 to -.05em, weight 300-550. H2 = .58 or .85 of H1, pick one. Body 16-20px in fixed rem (never scale the whole page from vw; clamp() only on display sizes). Mono labels 11-13px, never under 11.
- A second voice needs a job: italic = the variable part, mono = read from a system. A light (300) mono at display size + a neutral sans for reading is a voice no default theme has.
- One radius value (0-4px technical, 2 default). Spacing 4 8 12 16 24 40 64 104 160. 12 columns, 1200-1280 wide, 24 gutter.
- Motion: UI 150-200ms, reveals 700-900ms cubic-bezier(.2,.75,.2,1). Never animate ids, addresses or fixed facts.

## 3. Part patterns
| Part | Build this | Beat the usual version by |
|---|---|---|
| Hero | subject on one side, 2 lines, 1 sentence, 1 button, 1 link; a working input or callouts that carry facts | text never on the bright part of the subject; treat the image as a process (e.g. dither a real render into 2 tones with a visible cell), not a style |
| Nav | 4-5 links, section name + progress, 1 live fact, 1 action | under 8 items total, no badges, no floating chat bubble |
| Proof strip | ruled row: label / number / what it counts / source | every number has a source or a time |
| Features | ruled unequal cells, one drawing language; a real product panel per card with real field names, titled "(example)" | panel >= 40% of its cell, text >= 12px, one story across all panels and the numbers add up |
| How it works | pinned evidence panel + steps, including the REFUSED / failure branch | panel height follows its content |
| Data viz | position carries the variable | axes, units, colour = sign, tags never overlap |
| Tabs | the tab's picture IS the part it names; real ARIA tabs (roving tabindex, arrows, Home/End), no auto-advance | promote one fact per tab instead of four equal numbers |
| Comparison | only rows that differ, one row where the old way wins, dated source | no "Yes / Yes / Yes" rows, no 3-plan table with a highlighted middle |
| Terminal | real calls, meaning next to each name, one failure in the log | no fake browser dots |
| Receipt | inverted title bar, rows as value vs limit, tx/id | no empty third |
| Proof | prose with quiet underlines on the exact nouns, each opening its evidence on the page; things the reader can DO (checkboxes, a console that prints the expected output) | max 2 sidenotes per paragraph |
| Closing CTA | performs the product's verb on the product's object, result state in the headline | a touch path + a hint that disappears after first use |
| Footer | wordmark in the page material + one caption that says something | disclaimers live here, once |
| App shell | rail, status line, subject header, desk, context column | rail text >= 12px |
| Table | logo, number with a range bar, losses shown | status only where it differs |
| Empty / loading / error | draw the shape the data will take, say the first action, show a sample marked as sample | the error says what is still safe |
| Phone hero | promise + 2 actions + the whole subject in one 844px screen, callouts kept as static labels | never a shrunk desktop drawing |

## 4. Page composition
- 10-thumbnail test: draw the page as grey boxes. No two neighbours alike, at most 2 centred, at least one each of full-bleed, split-left, split-right, ledger, board/diagram. No layout used more than twice on a page.
- The subject persists and changes its JOB per section. Body copy never crosses it.
- The last screen is a moment. More than 40% of a screen without an object is a defect.
- HUD and captions live in reserved gutters, never on content.

## 5. Bans
Repeated labels (a LIVE pill on every row), raw lists, missing logos, rounded SaaS cards, decorative gradients, flat backgrounds, half-built sections, pill eyebrows, three equal icon cards, accordion FAQ, question headlines, filler words, em dashes, fake browser dots, accent colour on every second headline line, gradient word + blur ring + centred Inter hero (scores ~6.5 even with good content: content cannot rescue a template), the asterisk-marquee + "[02 / 10]" lockup, sparklines with no axis.

## 6. Data and honesty
- A real number has a source and a time. Fictional numbers say "Demo data" once per panel, and they must add up (rows sum to totals, odds to 100, dates in order).
- ONE number, ONE value everywhere: keep a facts list (caps, prices, counts) at the top of the page script and copy from it.
- Read every date, price and news line against the H1 and every other number before shipping. Headlines are claims too.
- Show one failure or one thing the product cannot do. Say what is NOT done yet in the main text, not only the footer. A demo that implies a live system says "once deployed" if it is not.
- Turn the reader's doubt into the headline ("Don't trust the label. Check it.") and list ways to verify that need no trust in the team.
- No dashboards full of zeros: an empty account gets a state, not a table of $0.00.

## 7. Performance
- WebGL hero: 30 fps cap, stop off-screen, sleep after 20 s idle, react to pointer or scroll. Phones and reduced motion get a 2-tone PNG poster and never download three.js (measured: mobile Lighthouse 54 -> 100).
- Heavy canvases, QR encoding, dither setup: initialise on approach (IntersectionObserver, rootMargin 300px).
- Marquee: one CSS keyframe on transform, duration computed from width, aria-hidden copy with untabbable links, stops on hover, focus-within, off-screen and reduced motion.

## 8. Bugs that keep coming back
- Descendant selectors leak into embedded panels: use `.steps>li>p`, scope background canvases with `>` or an id.
- `arr.map(fn)` passes the index as a second argument: wrap it, `arr.map(x => fn(x))`.
- A CSS guard outranking its own reveal (`html.js .x.pre .r` beats `.x.in .r`): use the same prefix on both and test "visible after enter".
- Touch fires pointerleave after every tap: ignore non-mouse pointerleave.
- An animated QR on a page must be a real, decodable code with an "example" payload.

## 9. Score before showing
Ten criteria, 10 points each, score = mean: subject, composition variety, type, colour/material, data honesty, detail/finish, motion, phone, performance, slop-free.
- Score each 1440x900 section AND the 390px phone view separately; ship with the LOWER score. Start at 6 and argue up or down with something visible.
- Caps (lowest wins): text over the subject / clipped / colliding -> 8.0; horizontal clip on phone -> 7.0; invented data not labelled -> 6.0; a banned item as the main content -> 6.5; empty panel or dead half screen -> 7.0.
- Pass = mean >= 9.0 after caps AND no criterion under 8. Name the weakest criterion, fix it, rescore.
- Measure, don't trust the eye: sample contrast pixels over images and 3D, zoom 2.5x on every text edge near an object, take screens after load / mid-scroll / at the end, at 1280, 1440, 1920 and 390.
- Score your work before AND after looking at the reference; keep the lower.
