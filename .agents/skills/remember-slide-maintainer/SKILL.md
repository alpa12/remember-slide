---
name: remember-slide-maintainer
description: Maintain and evolve the remember-slide Quarto revealjs extension. Use when Codex needs to modify, review, test, release, document, or debug this repository's Lua filter, CSS, example presentation, README, GitHub Pages workflow, or embedded user skill.
---

# Remember Slide Maintainer

## Core Workflow

Treat this repository as a reusable Quarto extension, not as a one-off presentation.

1. Inspect the existing files before changing behavior:
   - `_extensions/remember-slide/_extension.yml`
   - `_extensions/remember-slide/remember-slide.lua`
   - `_extensions/remember-slide/remember-slide.css`
   - `example.qmd`
   - `README.md`
   - `.github/workflows/publish-example.yml`
   - `_extensions/remember-slide/skills/remember-slide-user/SKILL.md`
2. Keep the public authoring syntax simple. The primary usage should remain:

```yaml
filters:
  - remember-slide
remember-slide:
  title: "Key points to remember"
```

```markdown
## {.remember-slide}

Important content to carry forward.
```

3. Preserve the generated-slide contract:
   - Marker slides are not kept as normal slides.
   - Each marker adds one cumulative item.
   - Previous items use `remember-slide-previous`.
   - The current item uses `remember-slide-current`.
   - The recap title comes from `remember-slide.title`.
   - CSS is loaded automatically unless `remember-slide.include-css: false`.
   - Recap font size is deterministic by default; revealjs `r-fit-text` must remain opt-in.
   - `.remember-slides` creates a full summary recap and styles all accumulated items as current.

## Implementation Guidelines

Keep `remember-slide.lua` small and predictable. Prefer Pandoc AST construction over raw HTML. Avoid JavaScript unless a feature cannot be implemented in Lua/CSS.

Support both marker forms:

```markdown
## {.remember-slide}

Heading marker content.
```

```markdown
::: {.remember-slide}
Fenced Div marker content.
:::
```

Support the full-summary marker:

```markdown
## Conclusion {.remember-slides}
```

When adding options, provide robust defaults, validate risky values, document the option in `README.md`, and demonstrate it in `example.qmd` only if it clarifies real usage.

When changing CSS classes or output structure, update both the CSS and the README option table. Keep styles revealjs-specific by scoping them under `.reveal`.

Keep recap slides space-efficient. Avoid narrow default max widths, centered list containers, large left padding, or generous vertical gaps; cumulative lists need most of the slide area.

## Validation

After implementation, run:

```bash
quarto render example.qmd
```

Then inspect the rendered HTML for:

- `remember-slide.css` included from `quarto-contrib/remember-slide`.
- Generated recap slides with `remember-slide remember-slide-recap`.
- Cumulative list growth across all remember markers.
- Previous/current classes on list items.
- The configured recap title from YAML.

Also validate the workflow YAML:

```bash
ruby -e 'require "yaml"; YAML.load_file(".github/workflows/publish-example.yml"); puts "workflow YAML ok"'
```

If `quarto check` fails but `quarto render example.qmd` succeeds, report the distinction; local Quarto self-checks can fail for environment reasons outside the extension.

## Release Hygiene

Keep generated render artifacts ignored by `.gitignore`:

- `example.html`
- `example_files/`
- `_site/`
- `.quarto/`

Do not move the user skill out of `_extensions/remember-slide/skills/`; it is intentionally bundled with the Quarto extension so installation can carry user-facing agent guidance along with the extension files.
