# Known Issues

Live tracking happens in [GitHub Issues](https://github.com/shubhkashyap06/portfolio/issues); this page summarises them.

| Issue | Status | Notes |
| --- | --- | --- |
| [#1 Hero section is blank on mobile for 3 seconds](https://github.com/shubhkashyap06/portfolio/issues/1) | Tracked | The first screen waits on the preloader and photo. Check with Slow 4G throttling; candidates are the photo size, font loading and the preloader length |
| `.env.example` mentions `ANTHROPIC_API_KEY` | To clean up | Left over from an earlier real-AI version. Nothing reads it, since the chat is fully in-browser |
| No résumé link | Waiting | `resume` is `null` in `profile.js`; add `public/resume.pdf` to turn it on |
| Custom domain | Waiting | `shubhkashyap.is-a.dev` is pending review ([is-a-dev/register#66994](https://github.com/is-a-dev/register/pull/66994)) |

## Reporting a problem

Open an issue with:
- what you saw and what you expected
- device and browser
- steps to reproduce, plus a screenshot if it's visual

Commits that fix an issue include `Fixes #<number>`, so the issue closes automatically.
