# Section

Vertical rhythm primitive. Wraps a chunk of related content with consistent breathing room above and below.

- Top/bottom padding: `--spacing-4xl` (80px) default, `--spacing-6xl` (128px) for major beats like the hero or a closing CTA.
- Always sits inside a `Container`.
- No background by default — the page is paper. If you need an inverse section (ink background, paper text), invert at the section level, never at child element level.

```html
<section class="container" style="padding-block: var(--spacing-4xl);">
  <h2>Section title</h2>
  <p>…</p>
</section>
```

## Inverse section

```html
<section style="background: var(--ink); color: var(--paper);">
  <div class="container" style="padding-block: var(--spacing-6xl);">…</div>
</section>
```

When inverting, use `secondary-inverse` button variants and keep the green accent unchanged — `--green` reads well on both paper and ink.
