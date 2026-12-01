# Query fields

The structured fields every Cutsheet film carries (record schema v0.3) and how to filter on them
with `search_launch_videos`. Every card returns the values plus `fieldConfidence` per field:
`high` means measured from the film's data, `medium` means a vision pass or a value near a
threshold, `none` means not settled (the field is null and won't match a filter).

## Fields

### `openingType` (card: `opening.type`)

What the first shot is.

| Value | Means |
|---|---|
| `product-ui` | The product's interface: a recording, rebuilt UI or a mockup. |
| `product-hero` | The physical product, filmed with a camera. |
| `3d-reveal` | A CG or 3D-rendered reveal of the product or a brand object. |
| `founder-to-camera` | A founder or presenter speaking on camera, to the lens or interview-style. |
| `b-roll` | Mood footage of places, people or objects that doesn't stage a problem. |
| `type-card` | A text card. |
| `logo` | The logo or wordmark. |
| `problem-scene` | A staged scene of the pain the product solves. |
| `other` | None of these. |

### `firstProductSec` (card: `opening.firstProductSec`)

Seconds until the product first appears. Range filter: `{max: 2}`.

### `renderStyle` and `renderShare` (card: `renderStyle {primary, styles, shares}`)

How the film is made, per shot, weighted by runtime.

| Value | Means |
|---|---|
| `live-action` | Filmed: people, places, real objects, a screen filmed on a real device. AI footage that imitates film counts. |
| `screen-capture` | Product UI, recorded or rebuilt in motion graphics. |
| `motion-2d` | Flat type, logos, shapes, illustration. |
| `3d` | CG renders. |
| `mixed` | `primary` only: no style has 60% of the runtime. |

`renderStyle: ["3d"]` matches films whose primary style is 3D or that spend at least 10% of the
runtime in 3D. For an exact share, use `renderShare`: `{"3d": {"min": 50}}`,
`{"live-action": {"max": 0}}` (no filmed footage at all).

### `narration`

| Value | Means |
|---|---|
| `voiceover` | Speech, at least 75% of it over shots where the speaker isn't on screen. |
| `on-camera` | Dialogue or speaking to camera: at least 60% of speech from people on screen. |
| `text-only` | No narration; added on-screen text carries the message. |
| `music-only` | No narration and no added text. |
| `mixed` | Both kinds of speech. |

### `onScreenTextDensity`

Text added in the edit: titles, supers, callouts, captions, type cards. Text inside product UI, on
devices or signage, and a logo end card don't count.

| Value | Means |
|---|---|
| `none` | No added text. |
| `light` | Added text on under a third of the runtime, no running captions. |
| `heavy` | A third or more, or burned-in captions. |

### `firstCutSec` and `longestTakeSec` (card: `takes`)

Seconds, computed from the shot timings. `firstCutSec` is when the first cut lands (the end of
shot 1); for a one-shot film it is the film's length. `longestTakeSec` is the longest single shot.

### `productCoverage`, `productCoverageAt6s` and `productPosition` (card: `placement`)

How much of the frame the product fills and where it sits, from a Jev (TypeSafe) box on the middle
frame of every shot. Jev's image questions are a preview, so these are a second opinion: their
`fieldConfidence` is `medium` at best, and `low` when boxes were shaky.

| Filter | Means |
|---|---|
| `productCoverage` | Time-weighted percent of the frame the product box (the UI or the device, whichever is the main subject) fills, counting 0 while no product is on screen. Range: `{min: 40}`. |
| `productCoverageAt6s` | The same over the first six seconds. |
| `productPosition` | Thirds cell of the product box centre for most of its screen time: `top-left` ... `middle-centre` ... `bottom-right`. Nearly every film sits `middle-centre`, so this mostly finds the exceptions. |

Cards also list `reviewFields`: fields where Jev's second opinion disagrees with the label. The label
stands; treat it as slightly less certain. `get_shot_breakdown` shots carry `placement` with the
product and face boxes as fractions of the frame, which is enough to plan a crop.

## Recipes

| Ask | Arguments |
|---|---|
| Opens with a 3D product reveal under two seconds | `{filters: {openingType: ["3d-reveal"], firstProductSec: {max: 2}}}` |
| Voiceover with zero on-screen text | `{filters: {narration: ["voiceover"], onScreenTextDensity: ["none"]}}` (if empty, widen to `["none", "light"]` and say so) |
| A single continuous take before the first cut | `{filters: {firstCutSec: {min: 8}}, sort: "firstCutSec"}` |
| Founder talking head on LinkedIn | `{filters: {openingType: ["founder-to-camera"], narration: ["on-camera"], platform: ["linkedin"]}}` |
| UI demo with no people and no voice | `{filters: {renderShare: {"live-action": {"max": 0}}, narration: ["text-only", "music-only"]}}` |
| Skit that opens on the problem | `{filters: {openingType: ["problem-scene"]}}` |
| Fast product reveal in a short vertical | `{filters: {aspectRatio: ["9:16"], durationSec: {max: 30}, firstProductSec: {max: 1}}}` |
| Lots of kinetic type | `{filters: {onScreenTextDensity: ["heavy"], narration: ["text-only"]}}` |
| The product fills the frame | `{filters: {productCoverage: {min: 40}}, sort: "productCoverage"}` |
| Product up front in the first six seconds | `{filters: {productCoverageAt6s: {min: 30}}}` |
| Product framed off-centre | `{filters: {productPosition: ["middle-left", "middle-right"]}}` |

Free text still works and maps common phrases onto these fields ("3D reveal", "voiceover", "no
on-screen text", "single take", "to camera", "problem scene"), but hard filters are exact. Use
`query` for things the fields don't cover (a company, a look, a word in a shot description).

## Other filters

`platform` (`x`, `linkedin`, `instagram`), `aspectRatio`, `durationSec`, `hookSec`,
`productUiPct`, `founderTalkingPct`, `textCardPct` (percent ranges), `dimensionality`,
`background`, `uiPresentation`, `category`, `launchType`, `tags`, `voiceover`, `dateFrom`,
`dateTo`. Sorts: `relevance`, `views`, `likes`, `newest`, `engagementRate`, `overperformance`,
`hookSec`, `shortest`, `firstCutSec`, `longestTakeSec`, `productCoverage`.
