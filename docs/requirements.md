# Technical requirements

## Purpose and scope

Leemo Cocktails is a static, single-page cocktail bar presentation. It runs entirely in the browser and provides navigation, menu browsing, a drink detail dialog, a drink-finder quiz, brand storytelling, visiting information, and a demo booking form. It has no reservation service or customer account workflow.

## Runtime requirements

Use a modern browser with JavaScript, CSS Grid, Flexbox, custom properties, `clamp()`, and SVG support. Styles also use `100svh`, safe-area environment variables, `color-mix()`, `backdrop-filter`, and `text-wrap: balance`. Exact browser compatibility has not been tested.

| Dependency | Source | Role |
| --- | --- | --- |
| GSAP 3.12.5 | cdnjs.cloudflare.com | Timelines, transforms, ticker, and pointer effects |
| ScrollTrigger 3.12.5 | cdnjs.cloudflare.com | Scroll progress, section pinning, and animation refresh |
| Lenis 1.1.13 | unpkg.com | Smooth scrolling and velocity/direction reporting |
| Instrument Serif and Lora | fonts.googleapis.com and fonts.gstatic.com | Display and body typography |
| `img/1.webp` through `img/6.webp` | Local project files | Cocktail photography |

No npm packages, build scripts, server routes, API keys, or environment variables are configured. Local serving is useful for preview; deployment only needs static file hosting.

## Page requirements

| Area | Implemented behavior |
| --- | --- |
| Header | Home link and Menu, Ritual, Visit anchors; scroll background and directional hiding are connected to Lenis |
| Hero | Repeated headline, cocktail photo, generated lemon, shadow, location labels, and scroll cue |
| Marquee | Two generated rows; motion speed and skew respond to Lenis velocity when available |
| Manifesto | Static copy split into word spans for opacity animation |
| Menu | Six generated drink cards, introductory copy, progress line, and Visit link |
| Ritual | Four numbered panels with preparation copy and scroll stacking effects |
| Visit | Opening hours, address, contact text, and animated footer wordmark |

The menu movement distance is `max(0, track.scrollWidth - innerWidth)`. ScrollTrigger pins the menu and maps vertical scroll progress to that horizontal distance. Refresh invalidates the distance calculation. Font readiness and the window load event request a refresh.

## Content model

Each entry in `drinks` has the following fields:

| Field | Type | Use |
| --- | --- | --- |
| `name` | String | Heading and image alternative text |
| `img` | String | Relative image URL |
| `bg` | CSS color string | Card background custom property |
| `abv` | String | Visible ABV label and custom cursor text |
| `style` | String | Preparation and serving description |
| `price` | Number | Displayed as `$` followed by the value |
| `spec` | Array of string pairs | Ingredient names and measures |

The current data contains Leemo Sunset, Burnt Orange Sour, Blue Hour, Mission Paloma, Cucumber Martini, and Midnight Old Fashioned. Prices range from $15 to $18; ABV labels range from 11% to 32%. These values are authored display content, not calculated recipe or pricing results.

## Motion and responsive behavior

The head script adds the `anim` class only when reduced motion is off. The main script renders content before checking whether reduced motion is requested or GSAP/ScrollTrigger is unavailable. If either condition applies, it removes `anim` and exits before initializing motion.

With animation enabled, the introduction animates a counter from 000 to 100, reveals the hero, removes the loader, and restarts Lenis. The counter is a timed visual effect, not download progress. A six-second timeout forces the intro timeline to completion if it is still running.

Lenis is optional: if unavailable, GSAP and ScrollTrigger still initialize with native scrolling. The header's scroll-state updates are only registered with Lenis, and marquee velocity becomes zero without it.

At 760px and below, the establishment label is hidden, the header becomes two columns, Visit and ritual panel content use one column, and cocktail cards become 78vw wide. Animated horizontal menu browsing still applies on small screens. Pointer effects are initialized only for `(pointer: fine)` devices.

For reduced motion, CSS makes ritual panels non-sticky and enables horizontal overflow on the menu. The setting is read at initialization; the script has no media-query change listener, so reload after changing the preference when testing.

## Accessibility and state

The source includes an English document language, viewport settings, labeled navigation and sections, semantic articles, cocktail image alternatives, visible keyboard focus outlines, and hidden decorative artwork. Menu details remain visible without the custom View cursor. The drink dialog traps focus and closes with Esc, and the focus ring switches to cream on dark sections. These provisions do not establish full accessibility compliance; keyboard access to the horizontal content and visual contrast need browser review.

State is limited to in-memory animation values, pointer positions, and scroll position. The booking form validates locally and shows a demo confirmation; nothing is sent. There are no cookies, localStorage calls, or fetch requests. External font and script downloads still occur when the page is loaded online.

## Known limitations

- “Book a table” opens a demo booking form. It checks the opening hours and validates locally, but sends nothing and reserves nothing.
- No JavaScript means no generated cocktail cards or SVG lemon artwork.
- Missing GSAP/ScrollTrigger skips motion, but normal-motion CSS leaves the menu overflow hidden and may clip later cards.
- Missing Lenis disables header scroll-state updates and velocity-driven marquee variation.
- There is no pause control for the moving marquees; reduced motion skips their animation.
- All cocktail images are eagerly loaded; there is no asset build or optimization pipeline.
- The preparation story includes universal claims that do not match every individual recipe, such as every drink using 25 ml of lemon juice.
- Business content, content rights, and browser behavior require review before a public business launch.
