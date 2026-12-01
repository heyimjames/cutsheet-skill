---
name: cutsheet
description: Find, compare and learn from real tech launch videos through the Cutsheet MCP server (cutsheet.studio). Use whenever someone is planning, scripting, storyboarding, briefing or building a product launch video, launch film, announcement video, funding video, demo reel or sizzle for X, LinkedIn or Instagram, or asks for launch video references, examples, inspiration, "how did <company> open their launch video", hooks, pacing, shot lists, voiceover versus on-screen text, 3D product reveals or Remotion storyboards. Covers turning a brief into structured queries (opening type, render style, narration, on-screen text, takes), narrowing, pulling shot-level craft (camera, easing, transitions, palette, type), citing each film by Cut No. and company, and the Free versus Pro limits.
---

# Cutsheet

Cutsheet is a reference library of tech launch films, broken down shot by shot. It doesn't make
videos; it shows what worked in real ones, so whatever you script, storyboard or generate next is
grounded in films that shipped. Every film has a permanent **Cut No.** (for example `Cut 006`) and
structured fields you can filter on, so you can ask precise questions ("opens on a 3D reveal in
under two seconds", "voiceover, no on-screen text") instead of browsing.

This skill assumes the Cutsheet MCP server is connected (server URL `https://cutsheet.studio/mcp`,
sign-in through the browser; see https://cutsheet.studio/connect). If no `search_launch_videos`
tool is available, say so and point the user to that page rather than inventing references.

> ## Read this first: never invent a reference
>
> Only cite films the tools returned in this session. Never guess a Cut No., a company, a timing or
> a metric, and never describe a shot you haven't read in `get_shot_breakdown` or seen in a
> keyframe. If the library has nothing that fits, say so and show which filter to relax (empty
> searches return `relaxSuggestions`). Fields with `fieldConfidence` of `medium` came partly from
> a vision pass: say "about" for those, and check the keyframe before copying a detail.

## The workflow: brief, structure, style, craft, cite

### 1. Start from the brief

Before any call, pin down four things. Ask once if they are missing; otherwise state your
assumptions and go.

| Brief | Maps to | Example |
|---|---|---|
| **Format**: what kind of film (product demo, founder announcement, funding news, hardware reveal, brand film, skit) | `launchType`, `openingType`, `narration` | Funding note → `launchType: ["funding"]`, often `openingType: ["founder-to-camera"]` |
| **Platform**: X, LinkedIn, Instagram | `platform`, `aspectRatio` | Instagram reel → `platform: ["instagram"]`, `aspectRatio: ["9:16"]` |
| **Length** | `durationSec` | "about 30 s" → `durationSec: {min: 20, max: 45}` |
| **Audience and product**: developers, consumers, enterprise; software, hardware, AI | `category`, `renderStyle` | Hardware → `category: ["hardware"]`; dev tool → `category: ["devtools"]` |

### 2. Query by opening and structure first

The opening decides whether anyone watches the rest, so filter on structure before style. One
`search_launch_videos` call with hard `filters` beats several free-text calls.

- `openingType`: `product-ui`, `product-hero` (the physical product, filmed), `3d-reveal`,
  `founder-to-camera`, `b-roll`, `type-card`, `logo`, `problem-scene`, `other`.
- `firstProductSec` (range): when the product first appears. `hookSec` (range): when the first
  reason to keep watching lands.
- `firstCutSec` / `longestTakeSec` (ranges, from the shot timings): `firstCutSec: {min: 8}` finds
  long opening takes; sort with `sort: "firstCutSec"`.
- `productCoverage` / `productCoverageAt6s` (percent ranges) and `productPosition` (thirds cell):
  how much of the frame the product fills and where it sits, from Jev boxes. A second opinion with
  lower confidence: use them to rank or narrow, not as the only filter.

```json
{ "filters": { "openingType": ["3d-reveal"], "firstProductSec": { "max": 2 } }, "limit": 8 }
```

### 3. Narrow by render style and narration

- `renderStyle`: `live-action`, `screen-capture` (product UI, recorded or rebuilt), `motion-2d`,
  `3d`, or `mixed`. It matches the main style or any style with at least 10% of the runtime. For
  shares, use `renderShare`, e.g. `{"3d": {"min": 30}}` or `{"live-action": {"max": 0}}`.
- `narration`: `voiceover`, `on-camera` (dialogue or to camera), `text-only`, `music-only`, `mixed`.
- `onScreenTextDensity`: `none`, `light`, `heavy` (text added in the edit; UI text and a logo end
  card don't count).

```json
{ "filters": { "narration": ["voiceover"], "onScreenTextDensity": ["none", "light"], "platform": ["linkedin"] } }
```

If a search comes back empty, read `relaxSuggestions`: it names the filter to drop and how many
films that would return. Relax one filter at a time and tell the user what you relaxed. To see
more results, call again with the response's `nextArguments`.

Full definitions and more recipes: [references/query-fields.md](references/query-fields.md).

### 4. Pull the craft details

Pick 2 or 3 films from the cards (look at `strip`, the shot-by-shot kinds, and `takes`), then:

1. `get_launch_video` with `detail: "summary"` for sections and takeaways (cheap; use first).
2. `get_shot_breakdown` for each shot's timing, kind, camera move (labelled and measured),
   transition, easing, on-screen text and a keyframe. Use `fromSec` / `toSec` to read only the
   opening, and `includeFrames: false` when you don't need images.
3. `get_launch_video` with `detail: "full"` for the visual system: palette, background, type,
   2D/3D, UI presentation, cursor, music, voiceover, transcript.
4. `get_storyboard` with `format: "remotion"` and `adaptFor: {durationSec, aspectRatio}` to scaffold
   the user's own film from one reference's structure (their copy and brand become placeholders).

Then answer with specifics the user can act on, in the shape "first cut at [s], [transition],
[render style] on [background], [camera move] with [easing], first text at [s]", filled from the
breakdown, not "it feels premium".

### 5. Cite every film

Cite each film by Cut No., company and title, with its `url`, for example:
**Cut 013 · Nothing, Ear (note)** (link). Credit the company for its video and link the original
post (`playback.postUrl`) wherever you show a frame or clip. Play videos only through
`playback.postUrl` or `embedUrl`; source files are never available.

## Free and Pro, honestly

Tell the user which plan a step needs before spending calls on it. Every response carries
`usage` and `credits_remaining`; empty results and upgrade notices are not charged.

- **Free: 50 calls a month.** Search and every filter cover the whole library, and cards include
  the opening, render style, narration, text density, takes, timings and shot strip. Palette, look
  and pacing are left out. Deep craft (`get_shot_breakdown`, `get_storyboard`,
  `get_launch_video` `detail: "full"`) works only on **six free films**; the search caveat lists
  their ids. On any other film those calls return an upgrade notice at no cost.
- **Pro ($15 a month, $12 billed yearly): 1,000 credits a month** and every film in full, plus
  `find_similar`, `compare_launch_videos`, `find_technique_examples`, `plan_recreation` and
  `get_casting_sheets`.
- **Studio: 3,000 credits** plus `get_benchmarks`, `get_patterns` and `analyse_post_url`.

On Free, spend calls carefully: one well-filtered search, then deep calls on a free film that
fits. If the best match is gated, say so, show what the card already tells you (opening, style,
narration, timings, strip) and let the user decide whether to upgrade. Never present a gated
film's shots as if you had read them.

Credit costs and plan per tool: [references/tools.md](references/tools.md).

## Worked example

> "We're launching a hardware product on Instagram, 30 seconds, no presenter. Find references."

1. Brief: hardware reveal, Instagram, about 30 s, no person on camera.
2. `search_launch_videos` `{filters: {category: ["hardware"], durationSec: {max: 45}, narration: ["music-only", "text-only", "voiceover"]}, sort: "overperformance"}`.
3. Narrow: `openingType: ["3d-reveal", "product-hero"]`, then `renderStyle: ["3d"]` if they want CG.
4. `get_shot_breakdown` on the best match, `toSec: 5` to study the opening.
5. Answer with the opening's cut timings, camera moves and easing, cite "Cut 013 · Nothing, Ear
   (note)" with its link, and offer `get_storyboard` `adaptFor: {durationSec: 30, aspectRatio: "9:16"}`.

## Don'ts

- Don't paste a film's on-screen copy or post text as the user's script; reuse structure, not words.
- Don't claim a technique is common without numbers. Use the counts the tools return, or
  `get_benchmarks` on Studio, and say "in this library" (it is small on purpose: tens of films,
  read closely).
- Don't describe logos: the MCP never returns them. Describe the shot ("logo lands at 22 s on a cut").
