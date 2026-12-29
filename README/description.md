---
tagline: One small stylesheet out of all of a Hugo site's styles
---
A Hugo module that bundles every CSS, Sass and SCSS file among the assets of a site and of the modules it imports. It runs each bundle through [PostCSS](https://postcss.org), which drops the rules no page needs, adds the fonts, and makes the rest as small as it can. Files for dark mode, tablets, desktops, print and pages without scripts get bundles of their own, and so do those of a shortcode that a single page uses.
