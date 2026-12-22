# Architecture

The site is a single-page React app built with Vite, plus one separate static page for the race.

```
index.html              ← SEO/OG tags, fonts, theme applied before first paint
src/
  main.jsx              ← mounts <App />
  App.jsx               ← routing, page curtain, preloader, nav, footer, Ask AI
  pages/                ← Home, ProjectsPage, ProjectPage
  components/           ← one file per section or widget
  lib/                  ← router, projects helpers, Ask AI engine, effects
  hooks/index.js        ← smooth scroll, in-view, scroll progress, theme, clock, typewriter
  data/                 ← profile.js (all content), knowledge.js (extra Q&As)
  styles/global.css     ← design tokens + all styles
public/
  journey/index.html    ← "World of Shubh" race, self-contained
  videos/               ← project demo videos and previews
vercel.json             ← SPA rewrites + long cache for /assets
```

## Routing

There's no router library. `src/lib/router.jsx` is about 80 lines:

- **Paths:** `/`, `/projects` and `/projects/<slug>`.
- `navigate(to)` calls `history.pushState` and fires a custom `routechange` event. `usePath()` listens for it (and for `popstate`), so Back and Forward work.
- `<Link>` intercepts normal left clicks but lets Ctrl/⌘/Shift-clicks open new tabs as usual.
- `goSection(id)` scrolls to a home-page section, and first navigates home if you're on another page.
- **Hash mode:** with `VITE_ROUTER=hash`, routes become `#all-projects` and `#project-<slug>`, which is used for a single-file preview build that has no server rewrites.

## Page transitions

`App.jsx` keeps two values: `path` (where the URL is) and `shown` (what's rendered). When they differ:

1. The curtain covers the screen and shows the destination's name.
2. After 650 ms the page swaps underneath and scroll resets to the top (both Lenis and the window).
3. The curtain lifts, and if `goSection` queued a section, the page scrolls to it.

With reduced motion, all of this happens instantly.

## The intro

`Preloader` plays once per browser session (stored in `sessionStorage`) and is skipped entirely for reduced-motion users. Smooth scrolling (`useSmoothScroll`) only starts after the preloader finishes.

## Home page

`pages/Home.jsx` decides the section order:

| Section | Component | Notes |
| --- | --- | --- |
| Intro + About | `Hero.jsx` | Pinned scroll scene: the title rises away and the photo flips into the About layout. Phones get a static version |
| Tech Stack | `Skills.jsx` | Three columns of chips; `strong` items are highlighted |
| Selected work | `MacScreen.jsx` | MacBook mockup with a dock of projects |
| Experience | `Experience.jsx` | Wavy timeline that draws itself, plus hackathon results |
| Contact | `Contact.jsx` | Copy-email button, socials, a form that prepares an email |

Always on screen: `Nav` (top pill + side menu + theme toggle), `FitCheck` ("Ask your AI how I'd fit"), `Footer` (animated scene on home; the `ErrorRunner` mini-game on project pages) and `AskAI`.

## Project pages

`lib/projects.js` reads `profile.projects` and provides helpers:

- `findProject(slug)`
- `primaryLink(p)`: the live site if there is one, otherwise the repo
- `videoOf` / `previewOf` / `posterOf`: only return a file if the project sets one, so there are never 404s
- `addressOf(p)`: the short URL shown in the fake browser bar

## Hooks (`src/hooks/index.js`)

| Hook | What it does |
| --- | --- |
| `useSmoothScroll` | Lenis smooth scrolling, exposed as `window.__lenis` |
| `useInView` | IntersectionObserver for reveal-on-scroll |
| `useScrollProgress` | 0→1 progress of an element through the viewport (drives the hero scene) |
| `useTheme` | Light/dark toggle saved in `localStorage` |
| `useClock` | Live local time for a time zone |
| `useTypewriter` | Types and erases a list of words |

## Small effects worth knowing

- **`lib/shatter.js`**: closing the Ask AI panel clones it, then drops every letter with gravity. Working on a copy keeps React's DOM untouched.
- **`components/ErrorRunner.jsx`**: an endless runner in the project-page footer where a pixel developer jumps over errors (`404`, `CORS`, `undefined`…). The best score is kept in the browser.
