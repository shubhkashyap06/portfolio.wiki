# World of Shubh Race

A four-lap race against me where I tell my story in anime-style dialogue, one chapter per lap. It lives at **`/journey/index.html`**, linked from the menu, the About block and the footer.

## Why it's a separate page

- **Zero cost to the main site.** No game library and no game code in the React bundle; the race only loads when someone opens it.
- **One self-contained file.** Plain `<canvas>`, CSS and JavaScript in `public/journey/index.html`.
- `vercel.json` excludes `/journey/*` from the SPA rewrite, so it's served as-is.

## Story structure

| Lap | Chapter | Scenery |
| --- | --- | --- |
| 1 | Where it started (8th class, JEE) | Hometown |
| 2 | SRM & hackathons (SIH, Heisen Hack, Confluence, HackTrax) | SRM campus |
| 3 | EvoDoc (FounderX, CTO, BioNEST) | Startup city at night |
| 4 | Building now (Gen AI internship, Killswitch, PanelKit, TaskOrbit, what's next) | Coast road at sunset |

## Editing the story

At the top of the script:

| Constant | What it holds |
| --- | --- |
| `CONFIG.links` | Portfolio, GitHub, LinkedIn, email |
| `CHAPTERS` | Each lap's title, intro and outro lines |
| `STOPS` | Roadside boards: `lap`, `title`, `tag`, `res`, optional `podium: true`, and the `say` lines |
| `LINES` | Hello, win and lose lines |

A dialogue line is `[face, text]` or `[face, text, impactWord]`:

- **Faces:** `smile`, `grin`, `serious`, `shout`, `wink`
- The optional third item shows a manga-style impact word, for example `["shout","We finished 4th!","TOP 4"]`.

```js
{ lap:4, title:"PanelKit", tag:"Project", res:"In production",
  say:[["grin","PanelKit: a headless CMS…"],["shout","It's live at a school in Patna!","LIVE"]] }
```

Progress dots along the top show each stop; gold dots are podium finishes.

## Controls

| | Laptop | Phone |
| --- | --- | --- |
| Accelerate | ↑ / W | automatic |
| Brake | ↓ / S | BRAKE button |
| Steer | ← → / A D | hold ◀ ▶ |
| Skip a line | Enter | tap the speech box |
| Autopilot | C | button |
| Back to portfolio | Esc | button |

## Design rules

- My car stays with you at any speed, so the story never runs ahead or behind.
- Crashing slows you down but never counts as a lap.
- Autopilot can finish the whole race; steering takes over at any time.
