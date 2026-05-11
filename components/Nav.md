# Nav

Top-of-page navigation. Two modes:

1. **Default** — sticky, paper background at 70% opacity with backdrop blur. Ink text.
2. **Overlay** — fixed over a dark hero (e.g. project pages). Transparent until scrolled past 80px, then ink/70% + backdrop blur. Paper text.

## Anatomy

- Left: three-line wordmark in Funnel Display, 14px, weight 500. (e.g. `Topp / Brocales / Designer`)
- Right: nav links (`Work`, `About`) at `--text-nav`, plus a primary `Button` CTA.
- Active route uses an underline (`underline-offset-4`).

## Layout

- Sits inside a `Container`.
- Vertical padding: `24px` (`py-6`).
- `display: flex; align-items: center; justify-content: space-between;`
- Link hover: `color: var(--green)`.

## Mobile

Hide secondary nav links below `md`. Keep the wordmark and the primary CTA only.
