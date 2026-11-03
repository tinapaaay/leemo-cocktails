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
  → Menu introduction → Six cocktail cards → Book a table
  → Ritual: Muddle → Squeeze → Shake → Garnish
  → Visit: hours, address, call-ahead information
  → Footer
```

The header gives direct links to Menu, Ritual, and Visit. Its brand link returns to `#top`. With motion active, anchor clicks use Lenis scrolling if available and native smooth scrolling otherwise. In the early-return path, anchors use the browser's default behavior.

## Menu browsing

In the animated experience, vertical scrolling pins the menu section and slides its track left to expose the remaining cards. The progress line follows scroll progress. Each card displays its number, ABV, image, name, ingredients, serving style, and price.

On fine-pointer devices, hovering a card tilts it and expands the custom cursor to show the card's ABV. Leaving the card resets its tilt and collapses the cursor. The same ABV is already printed on the card.

With reduced motion enabled, the menu is an ordinary horizontally scrollable area. If the animation libraries fail instead, this overflow rule is not enabled; the later cards may be clipped.

## Visit action

The menu's **Book a table** link navigates to Visit. The visitor can read the hours, address, and instruction to call ahead for tables of six or more. There is no form, booking confirmation, availability lookup, or server request. The displayed phone number must be dialed manually.

## Scroll and pointer states

- With Lenis active, the header gains a translucent background after 40px of scroll. It hides when scrolling down past 240px and returns when scrolling up or near the top.
- The hero pins while its text lines move apart and its artwork transforms.
- The ritual panels stack with shrinking and dimming effects as subsequent panels arrive.
- Fine-pointer movement drives hero parallax, card tilt, the magnetic Visit button, and the decorative cursor.
- Reloading reconstructs the page and animation state. No application preferences or visitor records are saved.
