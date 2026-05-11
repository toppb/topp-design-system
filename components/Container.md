# Container

The page-level horizontal frame. Every section of every page lives inside one.

- `max-width: 1280px`
- Centered (`margin-inline: auto`)
- Horizontal padding: **24px** mobile, **40px** md (`≥768px`), **80px** lg (`≥1024px`)

```html
<section class="container">…</section>
```

```css
.container {
  width: 100%;
  max-width: var(--container-max);
  margin-inline: auto;
  padding-inline: var(--container-px);
}
@media (min-width: 768px)  { .container { padding-inline: var(--container-px-md); } }
@media (min-width: 1024px) { .container { padding-inline: var(--container-px-lg); } }
```

Never nest containers. If a section needs to break the frame (full-bleed image), let the *child* extend, not the container shrink.
