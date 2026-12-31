# Page and interaction flow

## Initialization

1. The browser reads the static markup and inline styles, then requests Google Fonts and the external animation libraries.
2. The head script checks reduced motion and conditionally adds `anim` to the document root, which reveals the loader styling.
3. The main script creates six cocktail cards, inserts the hero photo and SVG lemons, generates the marquees, and splits selected text for animation.
4. If reduced motion is enabled or GSAP/ScrollTrigger is unavailable, the script removes `anim` and returns. Generated content remains in the document.
5. Otherwise, ScrollTrigger registers. Lenis initializes if available, and the intro timeline runs before the page's scroll and pointer effects take over.

## Visitor journey

```text
Open page
  → Opening animation, when enabled
  → Hero
  → Marquees
  → House rule manifesto
  → Tonight's pour: six drinks shown one at a time (pinned)
  → Menu introduction → Six cocktail cards (each opens the drink dialog) → Book a table
  → Ritual: Muddle → Squeeze → Shake → Garnish
  → Let the lemon pick: three-question drink finder
  → Visit: hours, address, call-ahead information, booking form
  → Footer
```

The header gives direct links to Menu, Ritual, Visit, and Book. The hero has its own **Book a table** button, and a floating Book button appears between the hero and the booking form (hidden from Tonight's pour through the menu, over the quiz, and over the ritual on phones). Its brand link returns to `#top`. With motion active, anchor clicks use Lenis scrolling if available and native smooth scrolling otherwise. In the early-return path, anchors use the browser's default behavior.

## Menu browsing

In the animated experience, vertical scrolling pins the menu section and slides its track left to expose the remaining cards. The progress line follows scroll progress. Each card displays its number, ABV, image, name, ingredients, serving style, and price.

On fine-pointer devices, hovering a card tilts it and expands the custom cursor to show "View". Leaving the card resets its tilt and collapses the cursor. Each card also shows a "View +" mark so touch visitors know it opens.

Clicking a card (or pressing Enter or Space on it) opens the full-screen drink dialog with a circle wipe. Previous/Next or the arrow keys step through drinks; Close or Esc returns focus to the card.

With reduced motion enabled, the menu is an ordinary horizontally scrollable area. If the animation libraries fail instead, this overflow rule is not enabled; the later cards may be clipped.

## Drink finder

Three questions (night, strength, taste) score the six drinks and show the best match in its own color. **See the drink** opens the drink dialog; **Start over** resets the quiz.

## Booking

Every **Book a table** link scrolls to the booking form under Visit. Times follow the opening hours (Monday closed, last seating one hour before close, same-day times start 30 minutes from now), and the form opens on the first date that still has a seating. A valid submission shows a short loading state on the button, then a demo confirmation. Nothing is sent, reserved, or stored. Tables for six or more are asked to call; the phone number must be dialed manually.

## Scroll and pointer states

- With Lenis active, the header gains a translucent background after 40px of scroll. It hides when scrolling down past 240px and returns when scrolling up or near the top.
- The hero pins while its text lines move apart and its artwork transforms.
- The ritual panels stack with shrinking and dimming effects as subsequent panels arrive.
- Fine-pointer movement drives hero parallax, card tilt, the magnetic Book buttons, and the decorative cursor.
- Reloading reconstructs the page and animation state. No application preferences or visitor records are saved.
