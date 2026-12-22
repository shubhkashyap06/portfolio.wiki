# Editing Content

Almost everything lives in **`src/data/profile.js`**. Change it, push, and Vercel redeploys. The Ask AI chat learns the new content automatically.

## Quick reference

| I want to change… | Edit |
| --- | --- |
| Name, role, location, status, email | top of `profile.js` |
| Hero title and typed tag | `heroTitle`, `heroTag` |
| About block | `about` |
| Experience timeline | `experience` (newest first; 5 fits best) |
| Hackathons | `hackathons` (newest first) and `hackathonStats` |
| Projects | `projects` |
| Tech Stack | `skills` |
| Story used by the chat | `journey`, `assistantFacts` |
| Chat greeting and suggestion chips | `assistant` |
| Extra chat Q&As | `src/data/knowledge.js` |
| Race dialogue and roadside boards | `CONFIG`, `CHAPTERS`, `STOPS`, `LINES` in `public/journey/index.html` |
| Colours and fonts | tokens at the top of `src/styles/global.css` |
| Footer scene text | `CONFIG` in `src/components/scene/shubh-footer.js` |

## Adding a project

Add an object to `projects`:

```js
{
  slug: "my-project",            // URL: /projects/my-project
  title: "My Project",
  role: "Solo builder",
  status: "Live",
  year: "2026",
  tagline: "One sentence on what it does.",
  stack: ["React", "Node.js"],
  color: "#7c7cff",              // accent on its page and in the dock
  live: "https://…",             // optional; without it buttons point to the repo
  repo: "https://github.com/shubhkashyap06/…",
  video: "/videos/my-project.mp4",            // optional
  preview: "/videos/my-project-preview.mp4",  // optional small muted loop
  poster: "/videos/my-project.jpg",           // optional
  highlights: [{ value: "1st client", label: "…" }],
  story: [
    { heading: "The problem", body: "…" },
    { heading: "What I built", body: "…" },
  ],
}
```

To make the chat recognise other names for the project (such as "panel kit" or "cms"), also add the slug and its aliases to `PROJECT_ALIASES` in `src/lib/assistant.js`.

## Skills

Each group has `items` and a `strong` list. Strong items are highlighted, and the chat says "It's one of his strongest tools."

## Photo, résumé, videos

- **Photo:** replace `public/me.jpg` **and** `public/me.webp` (square, black and white). If they're missing, a monogram shows instead.
- **Résumé:** add `public/resume.pdf` and set `resume: "/resume.pdf"`. The Résumé link appears automatically, and the chat starts offering it.
- **Videos:** follow `public/videos/README.txt`. Keep the full video under about 15 MB and add a small silent `-preview.mp4` so phones don't download the full file. The README has the exact `ffmpeg` commands used for PanelKit, which took it from 39 MB to 5.4 MB plus 1.4 MB.

## Teaching the chat something new

Add an entry to `src/data/knowledge.js`:

```js
{
  ask: ["does he know docker", "containers experience", "docker"],
  answer: "Yes… [link text](/projects/panelkit) works, **bold** works.",
},
```

Three to five phrasings is plenty; the search handles different wording, synonyms and typos. See [[Ask AI Assistant|Ask-AI-Assistant]].

## Checklist before pushing

- `npm run build` passes
- Open `/`, `/projects` and one `/projects/<slug>` page with `npm run preview`
- Ask the chat a question about whatever you changed
