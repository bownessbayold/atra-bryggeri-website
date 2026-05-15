# Images

The site ships with SVG placeholders so it deploys cleanly with zero
external assets. Replace these as real photography and a designed logo
become available.

## Files

| File                 | Purpose                                    | Replace with                                           |
|----------------------|--------------------------------------------|--------------------------------------------------------|
| `favicon.svg`        | Browser tab icon                           | Final logo mark, square, 64×64+                         |
| `apple-touch-icon.png` | iOS home-screen icon (180×180 PNG)      | **You must generate this.** See note below.            |
| `atra-logo.svg`      | Logo used in JSON-LD `logo` field          | Final logo lockup                                      |
| `og-cover.svg`       | Open Graph / Twitter card preview (1200×630) | A real photo of the site, dalen, or finished build   |

## apple-touch-icon.png

Cloudflare Pages does not generate PNGs. Until you generate one, you can
either:

1. Run any SVG-to-PNG tool against `favicon.svg` at 180×180, save as
   `apple-touch-icon.png`. e.g. `rsvg-convert -w 180 -h 180 favicon.svg > apple-touch-icon.png`
2. Or remove the `<link rel="apple-touch-icon">` line from `index.html`
   until you have one. iOS will fall back to a screenshot.

## Future image directories

When real photography arrives, suggested folder layout:

```
images/
  hero/             # 1600w + 800w variants, .webp + .jpg
  beer/             # bottle / glass shots
  place/            # Tinnsjå, Gausta, Vemork, småbruket
  social/           # additional OG variants
```

Add `<picture>` elements with `srcset` in `index.html` for responsive
loading. Lazy-load everything below the hero with `loading="lazy"`.
