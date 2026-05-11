# Claude instructions — Topp Brocales design system

When generating UI in a project that uses this design system, follow these rules.

## Always

- Use **CSS variables from [tokens/tokens.css](tokens/tokens.css)** rather than hard-coding hex values. If a value isn't in the token set, ask before inventing one.
- Wrap page content in the **Container** primitive — no page-level content should sit edge-to-edge above the `lg` breakpoint.
- Set headings in **Funnel Display, weight 500**, with the letter-spacing values defined per heading level. Set body copy in **Geist Sans, weight 400**.
- Use **`--green` (#006342)** as the *only* accent. No gradients, no secondary brand colors, no rainbow data viz. If you need differentiation, use ink/paper contrast or `--muted`.
- Default button shape is a **full pill** (`border-radius: 9999px`). Primary = green fill, paper text. Secondary = green outline, transparent fill.
- Cards use **`16px` radius**, never the pill radius.
- Selection state: green background, paper text. Don't override.

## Never

- Drop shadows on buttons, cards, or text. The system is flat.
- Mixing the display and body fonts within the same element.
- New colors. Extend `--muted` shades by adjusting opacity, not by adding new tokens.
- Tightening the container below the documented `px-6 / md:px-10 / lg:px-20` gutters.

## Type scale

The portfolio uses a "downshifted-one-step" scale from the Figma source — see [tokens/tokens.css](tokens/tokens.css) for exact px values. When in doubt:

- `h1` for the single page hero
- `h2` for major section openers
- `h3` for sub-section titles and large card titles
- `h4` for compact card titles, mobile heroes
- `body-lg` for lead paragraphs, `body` for everything else

Mobile (`max-width: 767px`) downshifts h1/h2/h3 further — already wired in `tokens.css`.

## Spacing

Use the named spacing tokens (`--spacing-2xs` … `--spacing-6xl`) for vertical rhythm between sections. Internal component padding can use raw px, but section-to-section gaps should land on a token.

## When asked to design a new page

1. Start with `<Container>` and a hero using `text-h1`.
2. Stack sections with `--spacing-4xl` to `--spacing-6xl` of vertical breathing room.
3. CTA at the bottom uses the **primary Button at size `lg`**.
4. If introducing imagery, mirror the [ProjectCard](components/ProjectCard.md) pattern: image fills, ink overlay at ~35% opacity, paper-colored display text on top.

## Reference implementation

The full production site lives in the parent portfolio repo. See [examples/landing.html](examples/landing.html) for a self-contained HTML reference.
