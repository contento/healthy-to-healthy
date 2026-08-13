# AGENTS.md

Sibling Marp deck to `../conten.to`, companion to the evergreen post
`content/{en,es,fr}/posts/healthy-to-healthy/healthy-to-healthy.md`. Same
pattern as `../the-new-job-market` — see that repo's `AGENTS.md` for the
full architecture writeup (fragment-based slides, manifests, localization
conventions). This file only notes what differs here.

## Standard workflow

**After every slide or theme change:**

1. `./build.sh --render` — run in the foreground, not background (marp-cli
   hangs waiting for stdin otherwise)
2. Copy rendered output to the blog:
   ```bash
   cp downloads/healthy-to-healthy.*.html downloads/healthy-to-healthy.*.pdf ../conten.to/static/slides/healthy-to-healthy/
   cp assets/*.css assets/*.png ../conten.to/static/slides/healthy-to-healthy/assets/
   ```
3. Commit and push.

## Build commands

```bash
./build.sh                   # assemble all editions (en + es + fr)
./build.sh en                # assemble one edition
./build.sh --render          # assemble all + render PDF, PPTX, HTML to downloads/
./build.sh --compress-assets # compress assets/ in-place
```

## Architecture

- `slides/NN-name[.lang].md` — one fragment per slide, no frontmatter
- `manifest.<lang>.txt` — ordered fragment list per edition
- `build.sh` concatenates fragments + prepends frontmatter → `healthy-to-healthy.<lang>.md` (gitignored, never edit directly)
- Localized slides: intro hook (02) and closing/CTA (13) only — everything
  else is shared across en/es/fr, matching the source-heavy body staying
  consistent across languages while framing adapts.
- Version: `v.1` at launch, bumped in `build.sh`'s footer string on content
  changes (this deck has no PowerShell build script, unlike NJM).
