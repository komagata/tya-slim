# tya-slim

Slim-style HTML templates for Tya applications.

## Install

```toml
[dependencies]
slim = { git = "https://github.com/komagata/tya-slim", tag = "v0.1.0" }
```

## API

```tya
import slim as slim

html = slim.Template.render("p Hello, #{user.name}", { user: { name: "Tya" } })
html = slim.Template.render_file("views/index.slim", data, { partials_dir: "views" })
```

Text and interpolated values are HTML-escaped by default. Use `== expr` only
for trusted raw HTML. Missing values render as empty strings by default; pass
`{ strict: true }` to raise on missing paths, unknown partials, or malformed
syntax.

Supported syntax includes two-space indentation, comments with `/`, `doctype
html`, tag text, `#id` and `.class` shorthand, `key=value` attributes,
`= escaped`, `== raw`, `| text`, `#{path}` interpolation, `- if`/`- else`,
`- for item in items`, and explicit partial rendering:

```slim
ul
  - for item in items
    == render "row", item
```

Partials are resolved from the `partials` option first. File partials require
`partials_dir`; names containing `..` or rooted paths are rejected.
