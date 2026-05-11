# ProjectCard

The signature card pattern. Used for case studies and any "tile that opens into a story."

## Variants

| Variant | Aspect ratio |
| --- | --- |
| `full` | `4/3` mobile, `1280/480` md+ |
| `compact` | `16/9` |

## Composition

1. `<article>` with `border-radius: 16px`, `overflow: hidden`, default background `--ink`.
2. Full-bleed `<img>` cover, `object-fit: cover`. On parent `:hover`, scale to `1.02` over 700ms.
3. Absolute overlay: `background: rgba(0,0,0,0.35)` over the entire card.
4. Foreground content, paper-colored:
   - **Mobile:** logo and title stacked, anchored bottom-left, `padding: 32px`, `gap: 16px`.
   - **Desktop (md+):** logo left, title right, vertically centered, `padding: 0 80px`, `justify-content: space-between`.
5. Logo renders at 135×39 (mobile) / 180×52 (desktop). Allow a `logoScale` multiplier.
6. Title: `--text-h4` mobile / `--text-h3` desktop, weight 500, letter-spacing `-1px`, paper.

## States

- Default: cursor pointer, wraps the entire card.
- Hover: image scales `1.02`, no other changes.
- `coming-soon`: render without the surrounding link.

## Don't

- Add drop shadows or borders.
- Replace the 35% ink overlay with a gradient.
- Use a non-paper text color on the overlay.
