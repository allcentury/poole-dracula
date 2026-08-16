# poole-dracula

A [Dracula](https://draculatheme.com) palette for [Poole](https://github.com/poole/poole) and [Hyde](https://github.com/poole/hyde). Drop-in dark theme, two stylesheets, no forking required.

![Example](screenshots/example.png)
<sub>Example from [allcentury.github.io](https://allcentury.github.io), the site this was extracted from.</sub>

## Why

Poole/Hyde ship with light backgrounds and eight optional [base16](http://chriskempson.github.io/base16/#default) accent colors for the sidebar and links, but no dark mode. This adds one.

It's an overlay, not a fork. It only contains the rules that change, loaded after `poole.css`/`hyde.css`, so you don't have to hand-edit or maintain a patched copy of either.

## Install

Copy `css/poole-dracula.css` and `css/poole-dracula-syntax.css` into your site, and add them after your existing stylesheets:

```html
<link rel="stylesheet" href="/public/css/poole.css">
<link rel="stylesheet" href="/public/css/hyde.css">
<link rel="stylesheet" href="/public/css/poole-dracula.css">
<link rel="stylesheet" href="/public/css/poole-dracula-syntax.css">
```

`poole-dracula-syntax.css` replaces Jekyll's generated `syntax.css` (Rouge/Pygments token colors); load it instead of that file, not alongside it.

If your `<body>` has one of Hyde's `theme-base-XX` classes for the sidebar/link accent, you can leave it or remove it, `poole-dracula.css`'s selectors are more specific and win either way.

## Customizing

The palette is defined once, as CSS custom properties at the top of `poole-dracula.css`:

```css
:root {
  --dracula-bg:        #282a36;
  --dracula-bg-alt:     #21222c;
  --dracula-bg-sidebar: #1e1f29;
  --dracula-fg:         #f8f8f2;
  --dracula-fg-body:    #e6e6e6;
  --dracula-comment:    #6272a4;
  --dracula-current:    #44475a;
  --dracula-purple:     #bd93f9;
  --dracula-pink:       #ff79c6;
  --dracula-green:      #50fa7b;
}
```

Override any of them in a stylesheet loaded after `poole-dracula.css` to retune the theme without touching its rules.

## Credits

- [Poole](https://github.com/poole/poole) and [Hyde](https://github.com/poole/hyde) by [@mdo](https://github.com/mdo), MIT licensed.
- [Dracula Theme](https://draculatheme.com) palette by Zeno Rocha and contributors.
- Syntax token mapping adapted from [dracula/pygments](https://github.com/dracula/pygments).

## License

MIT, same as Poole/Hyde.
