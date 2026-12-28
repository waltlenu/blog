# waltlenu.it

Personal site and blog, built with [Zola](https://www.getzola.org).
Live at <https://waltlenu.it>.

Minimal and typography-led: dark-first design, system fonts only, no third-party
requests, and a single small JavaScript file for the theme toggle.

## Quick start

The toolchain (Zola plus the linting tools) is managed with
[mise](https://mise.jdx.dev).

```sh
mise install
mise run preview
```

Then open <http://127.0.0.1:1111>.

## Tasks

| Task | Description |
| --- | --- |
| `mise run` | Full run: lint, clean, build and verify |
| `mise run generate` | Build the site (banner, lint, clean, build) |
| `mise run preview` | Build and serve locally |
| `mise run lint` | editorconfig, Markdown and prose linting |
| `mise run verify` | Link checking and secret scanning |

## Layout

- `content/` — pages and blog articles in Markdown
- `templates/` — Tera templates
- `sass/` — Sass source for the stylesheet
- `static/` — files copied as-is: icons, images, theme script, redirects
- `mise.toml` — tool versions and tasks

## License

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0).
See [LICENSE](LICENSE).
