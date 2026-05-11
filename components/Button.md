# Button

Pill-shaped action. Display font, medium weight, 200ms color transition. Whitespace is preserved (`whitespace-nowrap`) so labels never wrap.

## Variants

| Variant | Background | Text | Border | Hover |
| --- | --- | --- | --- | --- |
| `primary` | `--green` | `--paper` | none | bg `#004d33` |
| `secondary` | transparent | `--green` | 2px `--green` | bg `--green`, text `--paper` |
| `secondary-inverse` | transparent | `--paper` | 2px `--paper` | bg `--paper`, text `--ink` |

Use `secondary-inverse` only on dark/imagery backgrounds.

## Sizes

| Size | Font size | Padding |
| --- | --- | --- |
| `md` | 14px | `10px 20px` |
| `lg` | 18px (`--text-nav`) | `12px 24px` |

`lg` is the canonical CTA. `md` is for inline/nav placements.

## Shape

- `border-radius: 9999px` — always full pill, never rounded-rectangle.
- `display: inline-flex`, centered, `line-height: 1.12`.
- Focus ring: 2px green outline, 2px offset.

## HTML reference

```html
<a class="btn btn-primary btn-lg" href="#contact">Let's work together</a>
<button class="btn btn-secondary btn-md">Secondary</button>
```

```css
.btn {
  display: inline-flex; align-items: center; justify-content: center;
  font-family: var(--font-display); font-weight: 500;
  border-radius: var(--radius-pill);
  line-height: 1.12; white-space: nowrap;
  transition: background-color 200ms, color 200ms;
}
.btn-md { font-size: 14px; padding: 10px 20px; }
.btn-lg { font-size: var(--text-nav); padding: 12px 24px; }
.btn-primary { background: var(--green); color: var(--paper); }
.btn-primary:hover { background: var(--green-hover); }
.btn-secondary { border: 2px solid var(--green); color: var(--green); background: transparent; }
.btn-secondary:hover { background: var(--green); color: var(--paper); }
.btn-secondary-inverse { border: 2px solid var(--paper); color: var(--paper); background: transparent; }
.btn-secondary-inverse:hover { background: var(--paper); color: var(--ink); }
```

## Don't

- Add drop shadows.
- Change the radius to anything but `9999px`.
- Introduce a tertiary / link-style button — use a plain underlined link instead.
