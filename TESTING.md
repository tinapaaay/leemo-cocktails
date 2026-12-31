# Manual testing guide

These checkboxes are a test plan, not recorded passes. Documentation was checked against the source; interactive browser behavior has not been tested as part of this documentation update.

## Setup

Serve the project with Live Server or `python3 -m http.server 5500`, then open the local URL in a modern browser. Start with JavaScript enabled, internet access available, and reduced motion disabled. Record the browser, OS, viewport, and URL with each test run.

## Loading and content

- [ ] The opening counter reaches 100 and the loader disappears; scrolling becomes available.
- [ ] The hero photo, six cocktail images, and generated lemons display without broken assets.
- [ ] All six cards match the `drinks` array, including image mapping, ingredient measures, ABV, and prices.
- [ ] Fonts load online; blocking Google Fonts leaves readable serif fallback text.
- [ ] The console has no unexpected application errors and the network panel shows no missing local files.

## Navigation and scrolling

- [ ] The brand link reaches the top; Menu, Ritual, Visit, and Book reach their sections.
- [ ] With Lenis loaded, the header changes background after scrolling and hides/reappears with scroll direction.
- [ ] The hero pins and releases without covering later content.
- [ ] Vertical scrolling reveals all six menu cards and the menu-end link, then releases the menu pin.
- [ ] The menu progress line follows the horizontal track.
- [ ] Every Book a table control (hero, floating button, menu end, nav) reaches the booking form.
- [ ] The floating Book button appears after the hero, hides from Tonight's pour through the menu and over the quiz (plus the ritual cards on phones), and hides once the booking form is on screen.
- [ ] Booking: Monday shows Closed; after the last seating the form opens on the next open day with no error; guests stop at 5; Saturday times run 4 pm to midnight; a valid submission shows "Holding your table…" then a demo confirmation.
- [ ] Tonight's pour steps through all six drinks, then releases the pin.
- [ ] The quiz returns a drink after three answers; See the drink opens that drink's dialog; Start over resets.
- [ ] Ritual panels stack in order, and Visit remains reachable after the final panel.
- [ ] Resizing or rotating the viewport preserves access to every menu card and Visit.

## Pointer, mobile, and keyboard

- [ ] On a fine-pointer device, card tilt resets on pointer leave and the cursor shows "View".
- [ ] Clicking a card opens the drink dialog; Previous/Next and arrow keys step drinks; Close and Esc return focus to the card; Tab stays inside the dialog.
- [ ] Hero parallax and the magnetic button do not prevent clicking links.
- [ ] At 760px and below, navigation fits, Visit uses one column, and card text remains readable.
- [ ] On a touch device, vertical scrolling can reveal every card without pointer effects.
- [ ] Tab focus is visible, including the cream ring in the blue quiz section; all links activate with Enter.
- [ ] A keyboard-only visitor can inspect every card and reach Visit. Record any inability to reach off-screen cards as an issue.
- [ ] At 200% zoom, headings, ingredients, navigation, and visiting information remain usable.
- [ ] Screen-reader output gives meaningful section names and cocktail image alternatives without announcing decorative artwork.

## Reduced motion and dependency failures

Reload after changing reduced motion or a blocked dependency. These cases have different intended behavior and known limits.

- [ ] With reduced motion enabled, no intro, scroll animation, cursor animation, or sticky ritual stacking runs.
- [ ] In reduced motion, horizontal scrolling reveals all cocktail cards and their text.
- [ ] Block only Lenis: GSAP animations still run, anchor links use native smooth scrolling, and no Lenis exception prevents rendering. Header direction changes and velocity-based marquee variation are absent.
- [ ] Block GSAP or ScrollTrigger: generated content remains and the loader styling clears. Check and record the known risk of later cards being clipped by hidden menu overflow.
- [ ] Disable JavaScript: static sections remain; generated menu cards and artwork are absent.
- [ ] Block an image: the cocktail name remains available as the card image's alternative text.

## Deployment review

- [ ] Repeat the main journey on the hosted URL, including direct refresh and image loading.
- [ ] Confirm current menu season, prices, ABV labels, hours, address, and contact details with the intended site owner.
- [ ] Resolve the mismatch between the universal ritual copy and recipes that use different measures or techniques.
- [ ] Confirm permission to publish the photos, fonts, and other project content.

## Test run record

Copy this template for actual runs. Do not mark a case passed without executing it.

```text
Date:
Tester:
Browser and version:
OS and device:
Viewport and zoom:
URL:
Motion setting / blocked dependencies:
Cases executed:
Results and evidence:
Issues remaining:
```
