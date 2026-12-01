# Cutsheet MCP tools

Costs in credits (Pro and above) and the lowest plan that can call each tool. On Free, every
charged call counts as one of the 50 calls a month whatever its credit price; 0-credit tools don't
count. Empty results, unknown ids, errors and upgrade notices are never charged.

## Find

| Tool | Credits | Plan | Use it to |
|---|---|---|---|
| `search_launch_videos` | 2 | Free | Search and filter the whole library. Returns cards with the query fields, strip, timings and metrics. Start here. |
| `find_similar` | 2 | Pro | Widen a reference set from one film, ranked on structure, visual, pacing, composition or tags. |
| `get_company` | 2 | Free | Every launch from one company, with how its style changed over time. |
| `get_person` | 2 | Free | A founder's or poster's launch posts and metrics. |

## Read

| Tool | Credits | Plan | Use it to |
|---|---|---|---|
| `get_launch_video` | 3 | Free (summary; full on the free films) / Pro | Sections, takeaways and posting (`detail: "summary"`), or the visual system, audio, transcript and field sources (`detail: "full"`). |
| `get_shot_breakdown` | 3 | Pro (Free: the free films) | Every shot: timing, kind, camera move labelled and measured, transition, easing, on-screen text, keyframes; lens, light, J/L-cuts and sound events where measured. `fromSec`/`toSec`, `kinds`, `includeFrames`, `maxFrames`. |
| `compare_launch_videos` | 4 | Pro | 2 films side by side (4 on Studio): timings, composition, look, pacing, differences. |
| `explain_technique` | 1 | Free | Define a film-craft term (j-cut, whip pan, rembrandt light) with 3 library examples. |
| `find_technique_examples` | 2 | Pro | Every library example of one technique. |

## Make

| Tool | Credits | Plan | Use it to |
|---|---|---|---|
| `get_storyboard` | 4 | Pro (Free: the free films) | A film's storyboard as `markdown`, `json` beats or `remotion` sequences. `adaptFor: {durationSec, aspectRatio, product, fps}` retimes it to the user's film with placeholders for copy and brand. |
| `plan_recreation` | 4 | Pro | A shot-by-shot plan to recreate a film's structure, with production lanes and costs. |
| `get_casting_sheets` | 2 | Pro | The character and product sheets a recreation needs. |
| `get_posting_playbook` | 2 | Free | When and how launches were posted, as a schedule with copy templates. |

## Across the library (Studio)

| Tool | Credits | Use it to |
|---|---|---|
| `get_benchmarks` | 5 | Percentiles for hook, length, cuts a minute, composition and more, on a filtered slice. |
| `get_patterns` | 4 | Recurring hooks, openers, transitions, CTAs and logo reveals, with exemplars. |
| `analyse_post_url` | 10 | Queue an X or LinkedIn post for a breakdown; poll with `get_analysis_job` (0). |

## Your stuff

`list_collections`, `get_collection`, `save_to_collection`, `remove_from_collection` (0 credits,
Free: 3 collections). Edit Bay on Pro: `list_edit_bay_boards`, `get_edit_bay`, `export_edit_bay`,
`list_clips`.
