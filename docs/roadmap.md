# Roadmap

Work not yet done in this module.

- **Contrast for every colour.** `contrast()` answers white for any colour not
  written as `#rrggbb`, so also for the `rgb(…)` that Sass writes, however
  light it is. Make it read those, or fail on them.
- **Fall back from SVG to PNG.** Generate a PNG of each SVG image, similar to
  [postcss-svg-fallback](https://github.com/justim/postcss-svg-fallback).
- **More of PostCSS.** Consider [Rucksack](https://www.rucksackcss.org/docs/),
  for shorter font sources, easings and quantity selectors, and
  [momentum scrolling](https://github.com/yunusga/postcss-momentum-scrolling).
- **Web fonts as resources.** `css-bundles` does not fetch `.eot`, `.woff` and
  `.woff2` files from other sites, as Hugo did not know their types. See
  whether [that](https://github.com/gohugoio/hugo/issues/10286) is solved.
- **An example site that builds offline.** `exampleSite/assets/fonts.css`
  downloads a font from princexml.com, so the tests fail wherever that site
  cannot be reached.
