# custom-revealjs — astdeck Quarto format extension

A custom RevealJS format for teaching slide decks (`astdeck-revealjs`), used by
the [astamm.github.io](https://github.com/astamm/astamm.github.io) teaching
site. It bundles:

- the `astamm-theme` SCSS theme (was `ensai-theme.scss`),
- `code-pop.lua` — code-pop filter (view/copy on-disk qmd source),
- 9 slidecrafting scripts (`include-after-body`),
- the `codewindow` and `tabset` RevealJS plugins (vendored, inside
  `_extensions/astdeck/_extensions/`).

## Install

```bash
quarto add astamm/custom-revealjs
```

Then, in a deck that renders with this format:

```yaml
format: astdeck-revealjs
```

## Render

```bash
quarto render deck.qmd --to astdeck-revealjs
```

Dependencies: Quarto >= 1.4, R + packages for the executing chunks (see the
course setup guides).
