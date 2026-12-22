# Shubh Kashyap — Portfolio Wiki

Welcome! This wiki explains how my portfolio works under the hood: how it's built, how to change the content, and the decisions behind it. The [README](https://github.com/shubhkashyap06/portfolio#readme) covers the quick start; this goes deeper.

**Live site:** https://portfolio-livid-beta-79.vercel.app/

## At a glance

| | |
| --- | --- |
| Stack | React 19, Vite 6, plain CSS, Lenis smooth scroll |
| Runtime dependencies | 3 (`react`, `react-dom`, `lenis`) |
| Hosting | Vercel (static build, SPA rewrites) |
| Backend | None. Everything, including the Ask AI chat, runs in the browser |
| Content | One file: `src/data/profile.js` |

## Pages in this wiki

- **[[Architecture]]**: how the app is put together: routing, page transitions, components and hooks
- **[[Editing Content|Editing-Content]]**: change text, projects, skills, photo, résumé and videos
- **[[Ask AI Assistant|Ask-AI-Assistant]]**: how the in-browser RAG chat answers questions with no AI service
- **[[World of Shubh Race|World-of-Shubh-Race]]**: the canvas racing game that tells my story
- **[[Deployment and Domains|Deployment-and-Domains]]**: Vercel, routing rules and custom domains
- **[[Performance and Accessibility|Performance-and-Accessibility]]**: what keeps it fast and usable
- **[[Known Issues|Known-Issues]]**: open problems and what's planned

## Design goals

1. **Short on purpose.** The home page is five sections: intro, tech stack, selected work, experience, contact. The long story lives in the race.
2. **One source of truth.** Every word on the site, and everything the chat knows, comes from `src/data/profile.js`.
3. **No servers, no keys, no cost.** A static site on Vercel's free tier.
4. **Fun, but respectful.** Motion turns off for visitors who prefer reduced motion, and heavy extras only load when someone opens them.
