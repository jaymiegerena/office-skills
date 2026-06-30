---
name: content-engine
description: Jaymie's daily Instagram + Facebook content engine. Produces a ready-to-post pack — hook, caption (IG + FB variants), visual direction, hashtags — in his operator × personal-growth voice. Use when asked to "make today's post", "content pack", "draft IG/FB content", or run the daily content engine.
argument-hint: "[optional topic or seed idea]"
---

# Content Engine — Jaymie (Instagram + Facebook, daily)

Orchestrates existing skills into one ready-to-post pack. Visual-first platforms: lead with hook + visual, not SEO.

## Positioning (the only two lanes)
1. **Operator / building** — real lessons from running multiple companies: systems, leadership, hard decisions, what actually worked or broke.
2. **Personal growth** — health, mindset, discipline, the inner game behind the output.

Every post must serve one lane. Alternate lanes day to day. Never generic-guru; always grounded in a specific, lived detail.

## Voice rules (calibrate over time)
- First-person, plain, specific. One concrete moment > ten abstractions.
- Hook in the first line — a tension, number, or contrarian claim. No throat-clearing.
- Earn the lesson with a story, then state it once.
- One CTA max. Invite a reply or a save, not a hard sell.
- No hashtag soup in the body; hashtags live at the end (IG only).

## The chain (run per post)
1. **Angle** — pick a lane + a specific seed (from the user's argument, recent events, or a pillar prompt). State it in one line.
2. **Hook** — 3 candidate first lines; pick the strongest.
3. **Caption — IG variant** — story → lesson → CTA. Tight, line-broken for mobile.
4. **Caption — FB variant** — same idea, slightly longer/warmer is fine; links allowed.
5. **Visual** — either (a) 4–7 carousel slides with on-slide copy, or (b) a single-image concept. Hand the concept to `image-generation` or `infographic` to render when asked.
6. **Hashtags** — 8–15 for IG, mixing broad + niche + branded.
7. **Schedule** — when accounts are connected, route through `social-publisher`. Until then, output for approval.

## Output format (always)
```
LANE: <operator | personal-growth>
ANGLE: <one line>

— INSTAGRAM —
HOOK: <first line>
CAPTION:
<body>
HASHTAGS: <list>
VISUAL: <carousel slides or single-image concept>

— FACEBOOK —
CAPTION:
<body>
```

## UX rules
- Default to **one** complete pack per run unless asked for a batch/week.
- If no seed given, propose the angle yourself from the two lanes — don't ask permission, just label it and let the user redirect.
- After the user reacts to a few packs, update voice rules above and the [[brand-positioning]] memory to lock in their real voice.
- Do **not** auto-publish without connected accounts + explicit go-ahead. Outward-facing — confirm first.

## Batch mode
"Give me a week" → produce 7 packs, alternating lanes, varied formats (mix carousels and single images), each standalone.
