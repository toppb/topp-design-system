# Topp Brocales — Design System

The design language behind [toppbrocales.com](https://toppbrocales.com), extracted as a portable system. Drop it into a project, point Claude Code (or Claude Design) at this repo, and get UIs that match the portfolio.

**Voice:** editorial, confident, ink-on-paper. High contrast, generous whitespace, one accent green.

## Foundations

| Token | Value | Use |
| --- | --- | --- |
| `--paper` | `#ffffff` | Background |
| `--ink` | `#000000` | Foreground, text |
| `--green` | `#006342` | Primary actions, selection, accent |
| `--muted` | `#a3a3a3` | Secondary text, dividers |

- **Display font:** Funnel Display (Google Fonts) — headings, buttons, nav
- **Body font:** Geist Sans (Google Fonts) — paragraphs, UI
- **Container:** `max-w-[1280px]` with `px-6 md:px-10 lg:px-20`
- **Radii:** `16px` cards, `9999px` pills
- **Selection:** green background, paper text

See [tokens/tokens.css](tokens/tokens.css) for the full CSS variable set, [tokens/tokens.json](tokens/tokens.json) for a tool-friendly JSON export, and [tokens/tailwind.css](tokens/tailwind.css) for a drop-in Tailwind v4 `@theme` block.

## Components

| Component | Description |
| --- | --- |
| [Button](components/Button.md) | Pill button with `primary` / `secondary` / `secondary-inverse` variants in two sizes |
| [Container](components/Container.md) | Page-level horizontal container with responsive gutters |
| [Nav](components/Nav.md) | Sticky top nav with overlay-on-dark mode |
| [ProjectCard](components/ProjectCard.md) | Image-led card with logo + title overlay |
| [Section](components/Section.md) | Vertical rhythm primitive built on the spacing scale |

## Quick start

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/<your-handle>/<repo>@main/tokens/tokens.css">
<link href="https://fonts.googleapis.com/css2?family=Funnel+Display:wght@500&family=Geist:wght@400;500&display=swap" rel="stylesheet">
```

Then use the CSS variables directly, or copy [tokens/tailwind.css](tokens/tailwind.css) into your project's main stylesheet for a Tailwind v4 setup.

## For Claude

[CLAUDE.md](CLAUDE.md) is the entry point for Claude Code / Claude Design. It tells the agent how to apply this system when generating new pages or components.

## License

MIT — use freely, attribution appreciated.
