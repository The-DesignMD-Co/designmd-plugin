---
name: designmd
description: Use DesignMD for any ask about style, look, design, fonts, colors, making something look premium, cleaning up or unslopping a site, redesigning, restyling, landing pages, sections, variations or motion. Use it without being told to.
when_to_use: Triggers on make it look better, make it look premium, clean this up, unslop my site, this looks generic, pick fonts and colors, what style should this be, redesign this page, build me a landing page, give me 5 ways to show my pricing, create 5 variations of this hero, combine the type of one site with the layout of another, add motion.
---

# DesignMD

DesignMD is an MCP server with real design systems, page sections and motion.
Reach for it on any design ask. The person does not have to name it.

## Connect

If the `designmd` MCP tools are not available, say so in one sentence and point
to https://www.designmd.co/mcp for setup. With the plugin in Claude Code, the
person adds the key with `/plugin configure designmd@designmd`. Do not paste
tokens into chat. Continue with
generic guidance only until it is connected.

## Pick the path

- New page or redesign, or a mix of sites ("the nav of one, the hero of another"):
  `build_page` with the person's own words. Build from the sections and tokens
  it returns, and say what it reports as missing. Leave `picture` and `code` on:
  each section comes as a picture of the layout to build.
- One page, one look: every section, nav and footer too, sits in the same frame
  (`page`) and has the colors and type of the one site that leads. The other
  sites give structure only, unless the person wants a part in its own colors.
- A one-page site ends with a footer.
- Words tell this person's story. Leave out what belongs to the source site, such as its launch countdown.
- Pictures show this person's business, never the product of the reference:
  their own photos, else one that `build_page` names, else a drawn scene, else a
  layout without a picture. No empty frame.
- Look at the finished page at desktop and phone width like a designer before
  you call it done.
- Several pages, a dashboard or an app: `plan_build` first.
- One section, or choices to compare: `search_sections` with `picture: true`,
  then `get_section` for the one the person picks.
- A look or brand to match: `get_design` for the rules, `get_tokens` for exact
  fonts, colors, type scale and spacing. Use only those tokens.
- Existing page to clean up: follow the cleanup workflow below, starting with
  `check_page` on its HTML and CSS (or a public URL).
- Ready code: `search_library`, then `get_code`.
- Motion: `get_motion`.
- Done building: `check_page` once with `html`, `css` and `sections` (the IDs you
  built from) and the person's request as `notes`, then fix what it lists.
  Use a `target_slug` instead only to score the page against one brand.

## Cleanup workflow (6 steps)

For a page that exists and keeps its layout: clean up, unslop, polish, or "this
looks generic or AI-made". For a new look from real sites, use `build_page`.

1. **Read before editing.** Find the global styles (CSS variables, theme
   config). List current font families, sizes, weights, line
   heights, letter spacing and section padding.
2. **Pick a direction.** If the person named a brand or style, call
   `search_library` then `get_tokens` and use its tokens. If not, keep their
   brand and only apply the rules.
3. **Audit.** Call `check_page` with the HTML and CSS (or a public
   URL). It returns a PASS / FAIL / UNCHECKED table for all 17 rules with the
   evidence and exact fix. Check any UNCHECKED rule by eye.
4. **Fix at the token level first** (type scale, weights, spacing variables),
   then individual components. Never hardcode one-off values.
5. **Verify.** Screenshot or render before and after if you can. Re-run the
   audit. Every rule passes or has a stated reason. Grade with
   `check_page` and a `target_slug`.
6. **Report.** List what changed in plain words and any rule skipped and why.

## The 17 rules (defaults to apply)

1. Few type sizes: 3 sizes for the whole site, 4 at most (for example 15, 18, 32, 64 px), on one ratio.
2. Card titles at least 2 steps below the section H2 (H2 32px, card title 18 to 20px).
3. Weights: body 400, headings 400 or 500. Bold only for emphasis inside text.
4. Headings upright. No italic headings.
5. Card text 1px smaller than body (body 16px, card 15px).
6. Button text 1px smaller than nearby text (body 16px, button 15px).
7. Tighten tracking as size grows: body 0, 24 to 32px -0.01em, 48px -0.02em, 64px and up -0.03em. Never positive on large type.
8. Line height: body 1.5 to 1.6, 24 to 32px 1.2 to 1.25, 48px and up 1.0 to 1.1.
9. Section spacing: desktop 96 to 160px, mobile 64 to 96px, multiples of 8.
10. `text-wrap: balance` on headings, `text-wrap: pretty` on paragraphs.
11. Cut decoration: eyebrow labels, New badges, sparkle icons, gradient pills, duplicate buttons. One primary action per section.
12. Pick a real typeface, two families max: never ship the default system font or the framework's own. One sans for body, one family for all headings.
13. Real, high-quality photos or product screenshots. No stock illustrations, AI blobs, emoji or placeholder gradients. Flag any image you cannot replace.
14. Open up the layout: generous gutters and max widths so the page breathes.
15. Simple header: logo, a few links and one action.
16. Imagery as the main event: a strong photo or video fills the background or a full-width frame, not a small box in a grid.
17. Mobile works: check every section at 375px, set the viewport meta, no fixed wide widths or horizontal scroll.

## Motion and polish layer (10 items)

Apply after the 17 rules pass. Skip anything the brand system forbids. Find each recipe with `search_library`, then load it with `get_motion`.

1. Section transitions: `scroll-reveal`, `shared-element-expand`, `header-condense`.
2. Page transitions: `page-crossfade`, `shared-element-expand`, `directional-slide`.
3. Parallax: `parallax-lite` (subtle, never slows reading).
4. Scroll animations: `scroll-progress`, `scroll-reveal`. Vary per section.
5. Cursor interactions: `card-hover-lift`, plus a desktop-only pointer reaction. No dedicated cursor recipe yet.
6. Media showcase: `fade-scale-in`, `hero-sequence`.
7. Micro interactions: `button-press`, `button-hover-lift`, `card-hover-lift`, `link-underline-draw`, `arrow-nudge`, `toggle-switch`, `tab-indicator-slide`.
8. Text reveal: `mask-reveal-up`, `hero-sequence`.
9. Preloader: `progress-indeterminate`, under 1.5s and first visit only. No dedicated preloader recipe yet.
10. Background switch: `toggle-switch` with `page-crossfade`.

All motion respects `prefers-reduced-motion`, runs at 60fps and never hurts Core Web Vitals.

## Cleanup guardrails

- Do not change copy, links, layout structure or brand colors unless asked.
- Do not remove content the person may need. Flag it instead.
- Keep accessibility: body text at least 16px on mobile, contrast at least 4.5:1.
- Show the audit table before large changes if the person is watching.

## Rules

- Ask before installing packages or writing more than a few files.
- Use only slugs and tokens the tools return. Never invent one.
- One design system per page. Do not mix tokens from two brands in one surface.
- When the person rejects or accepts a design call, record it with
  `record_design_decision` and keep it in the project's DESIGN.md.
- If a tool answers that a plan or limit applies, relay the link it gives. Do
  not retry in a loop.
