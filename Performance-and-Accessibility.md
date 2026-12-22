# Performance and Accessibility

## Performance

**Keep the bundle small**
- Three runtime dependencies: React, ReactDOM, Lenis. No animation, UI or game libraries.
- The race is a separate static page, so its code never loads unless someone opens it.
- React gets its own long-cached chunk; `/assets` files are cached for a year.

**Media**
- A video only loads when a project sets `video`, so nothing 404s.
- The laptop mockup and cards play a small silent `-preview.mp4` loop, not the full video.
- Videos are H.264 with `+faststart`, so playback can begin before the download finishes.

**Do less on phones**
- Hover-only effects are switched off on touch screens.
- The hero's pinned scroll scene becomes a static layout on phones.

**Paint**
- The saved theme is applied in `index.html` before React loads, so there's no light/dark flash.
- Fonts are preconnected and use `display=swap`.

## Accessibility

- **Reduced motion:** `prefersReducedMotion()` skips the preloader, page curtain, shatter effect and smooth-scroll animations.
- **Skip link:** "Skip to content" jumps to `<main id="main">`, which can receive focus.
- **Keyboard:** the race works fully from the keyboard, Esc returns to the portfolio, and `<Link>` keeps normal Ctrl/⌘-click behaviour.
- **Decorative layers** (grain, curtain, the shatter copy) are marked `aria-hidden`.
- **Light/dark mode** with a remembered choice; dark (charcoal) is the default.

## SEO and sharing

`index.html` sets the `<title>`, meta description and Open Graph/Twitter tags. Each page also updates `document.title` (for example "Shubh Kashyap — AI Engineer & Full-Stack Developer").

## How to check

- Lighthouse in Chrome DevTools (mobile and desktop)
- DevTools → Network with **Slow 4G** throttling, to find what delays the first screen
- Rendering → **Emulate prefers-reduced-motion** to check the reduced-motion paths
