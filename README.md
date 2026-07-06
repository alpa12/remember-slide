# remember-slide

`remember-slide` is a reusable Quarto extension for revealjs presentations. It turns selected marker slides into progressive "remember this" recap slides.

Authors write a slide with the `.remember-slide` class and no visible title:

```markdown
## {.remember-slide}

This is an important point.
```

The extension removes that marker slide, stores its content, and replaces it with a generated recap slide. Each generated recap slide displays all remembered points encountered so far, with previous points faded and the current point emphasized.

## Installation

Install the extension from a GitHub repository:

```bash
quarto add OWNER/remember-slide
```

For local development, keep the extension in this repository under `_extensions/remember-slide/` and render `example.qmd` directly.

## Minimal Usage

```yaml
---
title: "My Talk"
format: revealjs
filters:
  - remember-slide
remember-slide:
  title: "Key points to remember"
---
```

```markdown
## First idea

Normal slide content.

## {.remember-slide}

The first idea the audience should carry forward.

## Second idea

More normal slide content.

## {.remember-slide}

The second idea, added to the same cumulative recap list.

## Conclusion {.remember-slides}
```

## Options

Configure the extension with the `remember-slide` key in YAML:

```yaml
remember-slide:
  title: "Remember this"
  previous-opacity: 0.35
  current-opacity: 1
  current-font-weight: inherit
  font-size: 0.72em
  dense-font-size: 0.62em
  dense-threshold: 4
  list-style-type: disc
  list-gap: 0.35em
  content-width: 100%
  content-max-width: none
  title-margin-bottom: 0.35em
  item-line-height: 1.15
  list-padding-left: 1.05em
  class: "remember-slide"
  summary-class: "remember-slides"
```

Available options:

| Option | Default | Description |
| --- | --- | --- |
| `title` | `"Remember this"` | The visible title used on generated recap slides. |
| `enabled` | `true` | Set to `false` to disable the filter for a document. |
| `include-css` | `true` | Set to `false` if you want to provide all CSS yourself. |
| `previous-opacity` | `0.35` | CSS opacity for earlier recap items. |
| `current-opacity` | `1` | CSS opacity for the current recap item. |
| `current-font-weight` | `"inherit"` | CSS font weight for the current recap item. Use markdown bold in the original item when you want emphasis. |
| `font-size` | `"0.72em"` | Stable font size for recap list content. |
| `dense-font-size` | `"0.62em"` | Stable font size used once the cumulative list is long. |
| `dense-threshold` | `4` | Number of cumulative items required before `dense-font-size` applies. |
| `list-style-type` | `"disc"` | CSS list marker style for the recap list. |
| `list-gap` | `"0.35em"` | Space between recap list items. |
| `content-width` | `"100%"` | Width of the generated recap list content. |
| `content-max-width` | `"none"` | Maximum width for the generated recap list content. |
| `title-margin-bottom` | `"0.35em"` | Space below the generated recap title. |
| `item-line-height` | `"1.15"` | Line height for recap items. |
| `list-padding-left` | `"1.05em"` | Left padding for list markers; lower it to align bullets further left. |
| `fit-text` | `false` | Opt-in escape hatch for revealjs `r-fit-text`; fixed font sizes are more stable. |
| `fit-threshold` | `3` | Number of cumulative items required before opt-in `fit-text` applies. |
| `fit-class` | `"r-fit-text"` | Revealjs class used when `fit-text` is enabled. |
| `class` | `"remember-slide"` | The slide class used to detect marker slides. |
| `summary-class` | `"remember-slides"` | The slide class used to generate a full summary recap where every item is current. |
| `previous-class` | `"remember-slide-previous"` | CSS class applied to previous items. |
| `current-class` | `"remember-slide-current"` | CSS class applied to the current item. |
| `content-class` | `"remember-slide-content"` | CSS class applied to the generated recap content wrapper. |
| `recap-class` | `"remember-slide-recap"` | CSS class added to generated recap slides. |
| `summary-recap-class` | `"remember-slides-recap"` | CSS class added to generated full-summary recap slides. |
| `slide-level` | inferred | Heading level used when a remember marker is written as a fenced Div. |

The default CSS is loaded automatically by the Lua filter. It uses custom properties set by the filter, so common visual details can be changed without editing `remember-slide.css`.

## How `.remember-slide` Works

A slide heading with the configured marker class is treated as a remember marker. Its heading text is ignored, and its body content becomes one recap item. The original marker slide is not kept as a normal slide.

This form is valid and recommended:

```markdown
## {.remember-slide}

Use short, memorable points.
```

Simple inline markdown is supported inside remember items, including emphasis, bold, inline code, links, and inline math.

You can also use a fenced Div marker when that fits a generated workflow better:

```markdown
::: {.remember-slide}
This point becomes a generated recap slide.
:::
```

Use `.remember-slides` when you want to show the accumulated list again with every item displayed as current, for example on a conclusion slide:

```markdown
## Conclusion {.remember-slides}
```

## Live Demo

The included GitHub Actions workflow renders `example.qmd` and publishes the result to GitHub Pages. After Pages is enabled for the repository, the demo will be available at the repository's GitHub Pages URL.

## Development

The extension files live in `_extensions/remember-slide/`:

- `_extension.yml` registers the Lua filter.
- `remember-slide.lua` detects marker slides, loads the stylesheet, and generates cumulative recap slides.
- `remember-slide.css` styles the generated revealjs recap slides.

This repository also includes two Codex skills:

- `skills/remember-slide-maintainer/` for maintaining this extension repository.
- `_extensions/remember-slide/skills/remember-slide-user/` for user-facing guidance that is bundled with the Quarto extension.

Render the example locally with:

```bash
quarto render example.qmd
```

Open `example.html` in a browser to inspect the generated revealjs presentation.

## GitHub Pages Workflow

The workflow at `.github/workflows/publish-example.yml`:

1. Checks out the repository.
2. Installs Quarto.
3. Renders `example.qmd` into `_site/`.
4. Uploads `_site/` as a GitHub Pages artifact.
5. Deploys the artifact with GitHub Pages deployment actions.

In the repository settings, set GitHub Pages to use **GitHub Actions** as the source.

## Known Limitations

- The extension targets `revealjs` output. If used with another format, it prints a warning and leaves the document unchanged.
- The recommended syntax is `## {.remember-slide}` for standard revealjs slide-level headings. Fenced Div markers are also supported and use the inferred or configured `slide-level`.
- Remember items are designed for concise slide content. Complex block layouts may render, but the default CSS is tuned for short recap points.
- The extension does not use JavaScript and does not add interactive revealjs behavior beyond generated slide content.
