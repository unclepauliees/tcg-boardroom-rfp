# PLAN — TCG × Boardroom RFP Response

## 0. Skill substitution note
`frontend-design` and `pdf-reading` are not present in this environment's skill catalog. Substituted:
- Design pass → `high-end-visual-design` (loaded). Its engineering guardrails (transform/opacity-only motion, no generic 1px-gray-shadow defaults, GPU-safe blur, spacing discipline, real entrance choreography) are adopted. Its *vibe archetypes* (OLED glass, neon mesh gradients) are **not** — they contradict the brief's locked material logic (concrete/brass/sage) and its banned-fonts list (Inter) directly conflicts with TCG's own CONFIRMED brand tokens. Client's real, already-shipped token system wins over a generic skill default every time.
- PDF extraction → done directly via the Read tool (native PDF support); no separate skill needed.
- `brand-review` will run against final slide copy per the brief, before delivery.

## 1. A dating problem in the source material — flagged, not silently resolved
The RFP (p3) states: proposal submission deadline **July 17, 2026**, agency presentations **July 20–23, 2026**. Today's date is **July 28, 2026** — after that window. Two readings: (a) the window already happened and this is a late/resubmitted response, or (b) the RFP dates are aspirational/template text and the real presentation is still ahead. I'm not guessing. Cover slide date renders as `[[CONFIRM: presentation date]]` in the flag color. Raised to Paul directly in chat.

## 2. Fabrication boundary (locked before writing any copy)
**Safe to state verbatim, with citation of source:**
- All Boardroom facts on RFP p.1–2 (KD/Rich co-founders, 52M monthly reach, Game Plan Summit, Sports Holdings portfolio incl. PSG/Gotham FC/Philadelphia Union, Members Club launched June 2025, film/TV slate).
- TCG's own published benchmarks and framework language from the capabilities deck (reach +50–75%, engagement +20–30%, sentiment 90%+, EMV 3–5x, "We Are Built Different," PR 4.0 model, generational audience data, client logos on p.15).
- TCG team names/titles as they appear in TCG's own Rare 1 proposal deck (Nicole Marzan/Founder, Kate Nelson/Partner, Louis Roger/Creative Director, Whitley Ngo/SVP).
- Rare 1's own stated target: 8–12 tier-1 placements in year one — cited as a TCG-authored precedent number, not claimed as a Boardroom-specific fact.

**Fabrication class — every instance gets `[[CONFIRM]]`:**
- Any *outcome, result, or number* attached to a named client (roster names are real; results are not sourced anywhere and are never stated).
- Any claim of a *relationship* with a named journalist, editor, or outlet (team slide, awards slide, moments map).
- All budget figures (no budget data exists in any of the three PDFs — every number on the Engagement Structure slide is directional and flagged).
- Case study slots in the appendix.
- The presentation date (see §1).
- TCG's listed contact email in the source deck reads as unfilled template text ("YourAgency@theconcretegrp.com") — flagged rather than reused as if real.

**One correction to the brief's own draft copy:** the brief's Slide 6 draft says "Emmy/Academy Award-winning film and TV slate." Per RFP p.1, *Two Distant Strangers* is Academy Award-winning; *NYC Point Gods* is Emmy-**nominated**, not Emmy-winning. Deck copy will read "the Academy Award-winning *Two Distant Strangers*, the Emmy-nominated *NYC Point Gods*." Overstating a win to the people who made the work is exactly the disqualifying error class the brief names.

## 3. Pacing math (resolved here, not discovered at QA)
Architecture = 26 numbered content slides + 4 Act-transition divider cards = **30 screens**. Dividers sit between acts (after slides 4, 10, 19, 23) rather than as a redundant title card before Cover or a trailing card after Close — Cover already opens the deck and Close already closes it. Dividers are near-zero-dwell (one line of type, ~8s each = 32s total). Content slides are not uniform 90s — allocated by weight:
- **Fast (~30–45s):** Cover, The Line, The Public Identity, Close — high-impact, low-copy, said not read.
- **Standard (~70–90s):** most Act I–III slides.
- **Heavy (~110–140s):** The Rubin Question, Three Roads, The Recommendation, 12-Month Roadmap, Measurement & KPIs.
Sum ≈ 35 minutes stage time + 32s dividers ≈ 35.5 min + **10 min discussion = ~45.5 min**, matching the RFP's 45-minute slot. Per-slide second targets are in SPEAKER_NOTES.md so pacing is checkable during rehearsal, not just asserted here.

## 4. Design token system (source of truth: `~/tcg-brand-system/tokens/tokens.json`, status CONFIRMED)
```css
:root {
  /* CONFIRMED — TCG Brand System v1.0, do not alter without brand sign-off */
  --concrete-black: #1C1C1A;
  --true-black:     #0F0F0D;
  --brass:          #C49A3C;
  --sage:           #7D8B6D;
  --off-white:      #ECEAE3;
  --mid-grey:       #4A4D45;
  --true-white:     #FFFFFF;
  /* neutral scale 0–950 ported 1:1 from tokens.json for text hierarchy */

  /* Flag color — deliberately OUTSIDE the brand palette so [[CONFIRM]] tokens
     are impossible to mistake for a design choice and trivial to grep. */
  --flag-bg:   #E8432E;
  --flag-text: #FFFFFF;
}
```
**Typography** — sans+sans+mono in three distinct registers (explicitly avoids the banned geometric-sans + high-contrast-serif pairing):
- Display: `Archivo Black` → `Arial Black, sans-serif` fallback. 100px+ headline weight, tight negative tracking. This is literally the face used on the real TCG capabilities-deck cover.
- Body: `Inter` → `system-ui, sans-serif` fallback. Editorial credibility at 16–21px.
- Utility/data/eyebrow: `Space Mono` → `Courier New, monospace` fallback. Kickers, slide numbers, footnotes, nav chrome, data labels.
- Scale ported from tokens (`xs 11 → 7xl 128px`), plus a `clamp(4rem, 11vw, 11.5rem)` hero step for the single "Architect of the Ownership Economy" reveal.

**Signature element — The Load Line.** A hairline horizontal rule sits under the kicker on every slide, drawn left-to-right on entrance (500ms). Weight and color are load-bearing information, not decoration: 1px `--brass` at 60% opacity on standard slides; thickens to 3–4px full-opacity `--brass` with `--sage` tick marks at content anchors on the five highest-stakes slides (Rubin Question, Public Identity, Recommendation, Ownership Index, Close). Slide counter and act label live directly on this line, set in Space Mono. A companion vertical spine (echoing the Rare 1 deck's red edge-bar) marks the three data/measurement slides only.

**Motion.** One page-load sequence per slide: load-line draws → kicker fades up (12px, 300ms) → headline fades up → body staggers 40–60ms/block. All via `transform`/`opacity` only. Slide transitions: 350–450ms, forward = content motion left/up, backward = right/down. `prefers-reduced-motion: reduce` → all entrances render in final state instantly, no animated transform.

**Data slides as real graphics, not boxed bullets:**
- *Three Roads* — three load-bearing columns; Road 2 (recommended) visually elevated, thickened brass border, "RECOMMENDED" tag.
- *The Ownership Index* — structural framework diagram (what it measures / launch moment / press strategy), explicitly a methodology diagram, not populated with invented output numbers.
- *KPI quadrants* — 2×2 grid mapped to the RFP's four named categories, each carrying TCG's real published benchmarks plus the brief's exec-specific metrics as *targets*, plus the named proprietary metric, **Citation Rate**.
- *12-Month Roadmap* — four horizontal beam segments (Foundation/Ignition/Altitude/Institution), each with deliverables + one stated success marker.

## 5. Build architecture (locked per review)
Single `TCG_Boardroom_Response.html`. All 31 slides render into the DOM at load (not mounted one-at-a-time) — required so `@media print` can paginate every slide, not just the active one. One `SLIDES` JS array of objects (`id, act, type, kicker, headline, body, graphic, notes, weight`) drives one generic renderer + four specialized renderers (`three-roads`, `ownership-index`, `kpi-quadrant`, `roadmap`). `SPEAKER_NOTES.md` is a manual 1:1 mirror of each slide's `notes` field — written from the same authoring pass so the two can't drift silently; cross-checked at QA.

Nav: ←/→ and Space advance; `Esc` opens a scaled grid overview (click/Enter to jump); `P` toggles a presenter-notes panel reading from `notes`. Counter shows content-slide progress (e.g. `07 / 26`); dividers show the act numeral instead.

`PLACEHOLDERS.md` is built incrementally, one line per `[[CONFIRM: ...]]` token, added the moment each token is written into `SLIDES` — not reconstructed by scanning the finished file.

## 6. Slide-by-slide outline (31 screens)

**ACT I — THE READ**
1. Cover — TCG × Boardroom. `[[CONFIRM: presentation date]]`. "Confidential."
2. The Line — "We don't chase noise. We build brands that last." (verbatim TCG line, capabilities deck p.2) + one bridge sentence to Rich.
3. What We Heard — RFP restated in 3 sentences: exec thought-leadership beyond sports is the highest-priority ask; corporate-comms visibility for the rest of the bench and the "next-era media company" story is second; Rubin is the stated reference point for ambition.
4. The Rubin Question — name it, agree on the read (fluency across ecosystems, earned media, elite-room access), then the reframe: proximity has inflated since 2019–24, conviction hasn't. Confident, not defensive — read-aloud checked at QA.
   *(divider: ACT I)*

**ACT II — THE THESIS**
5. The 2026 Cultural Read — four one-line forces (proximity inflation, celebrity/operator collapse, talent equity as decade-defining wealth story, trust migrating to individuals with track records).
6. What Rich Already Owns — KD partnership → Boardroom → Sports Holdings → Members Club → 52M reach → *Two Distant Strangers* (Academy Award-winning) / *NYC Point Gods* (Emmy-nominated). Framed as receipts, not résumé.
7. The Gap — "the gap isn't positioning, it's execution" (borrowed analytical move from TCG's own Hermès slide in the Rare 1 deck, reapplied to Boardroom).
8. The Public Identity — "The Architect of the Ownership Economy." One line, hero type.
9. Three Roads — Operator / Architect (recommended) / Institution table.
10. The Recommendation — Road 2 spine, Road 1 floor, Road 3 seeded Q4. Before/after framing.
    *(divider: ACT II)*

**ACT III — THE WORK**
11. The Narrative Architecture — three pillars (Ownership is the new fame / Media is infrastructure, not content / The next institutions are built by the talent).
12. Signature Idea 1 — The Ownership Index (methodology diagram).
13. Signature Idea 2 — The Off-Court List / convening play, tied to Game Plan Summit + Members Club.
14. Signature Idea 3 — The Crossover Play (direct answer to "beyond sports" mandate).
15. Always-On Press Engine — adapted from TCG's own News Desk model (trend interception / exposed-legacy story hooks / deeper-impact monitoring).
16. Moments Map — NYFW, Oscars, Grammys, Met, Cannes Lions, Davos-tier gatherings, All-Star, Game Plan Summit — role + reason per moment, explicit "presence without purpose" caveat.
17. Awards & Lists Strategy — TIME100 (named in RFP) as an 18-month dependency chain, not a submission.
18. Executive Bench — visibility plan for the rest of Boardroom leadership; founder-risk mitigation argument.
19. The Boardroom Corporate Story — Members Club, print magazine as evidence of next-era media company; target outlets by category.
    *(divider: ACT III)*

**ACT IV — THE PLAN**
20. 12-Month Roadmap — Foundation / Ignition / Altitude / Institution, deliverables + success marker each.
21. Team Structure — Marzan (Founder) + Nelson (Partner) senior oversight, day-to-day lead, Roger (Creative Director), Ngo (SVP). "We Are Built Different" senior-led argument. Relationship/comparable-client claims `[[CONFIRM]]`.
22. Measurement & KPIs — 2×2 quadrant mapped to RFP's four categories + Citation Rate.
23. Reporting Cadence — weekly/monthly/quarterly, what Boardroom sees when.
    *(divider: ACT IV)*

**ACT V — THE TERMS**
24. Engagement Structure & Investment — Foundation / Recommended / Ecosystem tiers, all figures `[[CONFIRM]]`.
25. Why TCG — five lines, no paragraph.
26. Close — return to the concrete line; one sentence on Rich in 12 months; contact block (`[[CONFIRM]]` on email).
    *(divider: ACT V — folds into Close, no separate card, per pacing budget)*

**Appendix (linked, not in linear flow):** case study slots (`[[CONFIRM]]` × N), media target list by tier, sample pitch angles, generational audience map (verbatim from TCG deck p.9), risk register.

## 7. Self-critique (one pass, applied above)
- Original slide 6 draft overstated an award — corrected (§2).
- Original architecture undercounted screens against the 90s/slide arithmetic — resolved with weighted pacing (§3), not by cutting content.
- Ownership Index risked reading as fabricated data if built as populated charts — rebuilt as a methodology diagram.
- Contact email in the TCG source deck is template text, not a real address — would have shipped as real if copied uncritically; now flagged.

## 8. Output location
All deliverables write to `~/tcg-boardroom-rfp/` (a clean new directory) rather than the current git repo root, which is on an unrelated branch (`deploy/cardi-b-proposal`) with a messy, unrelated working tree.
