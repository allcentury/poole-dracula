# poole-dracula

A [Dracula](https://draculatheme.com) palette for [Poole](https://github.com/poole/poole) and [Hyde](https://github.com/poole/hyde). Drop-in dark theme, two stylesheets, no forking required.

![Example](screenshots/example.png)
<sub>Example from [allcentury.github.io](https://allcentury.github.io), the site this was extracted from.</sub>

## Why

Poole/Hyde ship with light backgrounds and eight optional [base16](http://chriskempson.github.io/base16/#default) accent colors for the sidebar and links, but no dark mode. This adds one.

It's an overlay, not a fork. It only contains the rules that change, loaded after `poole.css`/`hyde.css`, so you don't have to hand-edit or maintain a patched copy of either.

## Install

### Jekyll, via `remote_theme` (recommended)

No files to copy or keep in sync. Add to `_config.yml`:

```yaml
remote_theme: allcentury/poole-dracula
plugins:
  - jekyll-remote-theme
```

`jekyll-remote-theme` is on GitHub Pages' allowed-plugins list, so this works on a plain Pages build, no GitHub Actions required.

Then load the two stylesheets after your existing `poole.css`/`hyde.css`, they're served from this theme's `assets/css`:

```html
<link rel="stylesheet" href="/public/css/poole.css">
<link rel="stylesheet" href="/public/css/hyde.css">
<link rel="stylesheet" href="{{ '/assets/css/poole-dracula.css' | relative_url }}">
<link rel="stylesheet" href="{{ '/assets/css/poole-dracula-syntax.css' | relative_url }}">
```

`poole-dracula-syntax.css` replaces Jekyll's generated `syntax.css` (Rouge/Pygments token colors); load it instead of that file, not alongside it.

If your `<body>` has one of Hyde's `theme-base-XX` classes for the sidebar/link accent, you can leave it or remove it, `poole-dracula.css`'s selectors are more specific and win either way.

### Manual / non-Jekyll

Copy `css/poole-dracula.css` and `css/poole-dracula-syntax.css` into your site and link them the same way. This path has no config integration, use the CSS custom property overrides below instead.

## Customizing

The palette is a set of CSS custom properties, with defaults matching the standard Dracula palette:

| Variable | Default | Used for |
|---|---|---|
| `--dracula-bg` | `#282a36` | Page background |
| `--dracula-bg-alt` | `#21222c` | Code blocks, table stripes |
| `--dracula-bg-sidebar` | `#1e1f29` | Hyde sidebar background |
| `--dracula-fg` | `#f8f8f2` | Headings, sidebar links |
| `--dracula-fg-body` | `#e6e6e6` | Body text |
| `--dracula-comment` | `#6272a4` | Muted text (dates, pagination, comments) |
| `--dracula-current` | `#44475a` | Borders, selection background |
| `--dracula-purple` | `#bd93f9` | Links, blockquote border |
| `--dracula-pink` | `#ff79c6` | Link hover, sidebar title |
| `--dracula-green` | `#50fa7b` | Inline code |
| `--dracula-red` | `#ff5555` | Syntax: errors |
| `--dracula-cyan` | `#8be9fd` | Syntax: types/classes |
| `--dracula-yellow` | `#f1fa8c` | Syntax: strings |
| `--dracula-orange` | `#ffb86c` | Syntax: emphasis |

**Via `remote_theme`**: set any of them under `poole_dracula:` in `_config.yml`, no CSS required:

```yaml
poole_dracula:
  purple: "#9580ff"
  pink:   "#ff92d0"
```

**Manual install**: override the custom properties in a stylesheet loaded after `poole-dracula.css`.

## Credits

- [Poole](https://github.com/poole/poole) and [Hyde](https://github.com/poole/hyde) by [@mdo](https://github.com/mdo), MIT licensed.
- [Dracula Theme](https://draculatheme.com) palette by Zeno Rocha and contributors.
- Syntax token mapping adapted from [dracula/pygments](https://github.com/dracula/pygments).

## License

MIT, same as Poole/Hyde.
