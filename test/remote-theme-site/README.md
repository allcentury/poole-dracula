# remote-theme-site

A throwaway Jekyll site fixture that builds against the *real* published
`allcentury/poole-dracula` repo via `remote_theme`, using the `github-pages`
gem instead of plain `jekyll`. That's the same gem GitHub's classic Pages
build uses server-side to enforce its allowed-plugins whitelist, so a
successful build here is evidence that `jekyll-remote-theme` (and this
overlay's front-matter/Liquid trick) actually work on Pages, not just under
a bare `jekyll build`.

It also sets a `poole_dracula` override in `_config.yml` so the build proves
the config path end-to-end, not just that the files copy over.

## Run it

```sh
cd test/remote-theme-site
bundle install
bundle exec jekyll build
grep -A3 ':root' _site/assets/css/poole-dracula.css
```

`--dracula-purple` in the output should be the overridden `#9580ff`, not the
stock `#bd93f9`, everything else should be untouched.

This pulls the theme from GitHub over the network (that's what `remote_theme`
does), so it only proves what's currently pushed to `origin/main`, not
uncommitted local changes.
