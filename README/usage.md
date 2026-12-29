Import the module in the site's configuration, and have Hugo write down which tags, classes and ids the pages use, as PostCSS keeps the rules for these alone:

```yaml
module:
  imports:
    - path: github.com/faetools/module-css-bundler
build:
  writeStats: true
```

Then render the `head/css` partial in the head of the site's base layout:

```go-html-template
{{ partial "head/css" . }}
```

The build needs [Dart Sass](https://sass-lang.com/dart-sass/) and the npm packages of [`package.json`](package.json). Copy that file into the site and run `npm install` before the first build.

### Where styles go

A file is bundled where its name does not start with an underscore and it lies in `assets/`, by itself or in one of these folders, any of which may be within `css/`, `scss/` or `sass/`:

- `dark/`, `tablet/`, `desktop/`, `print/` and `noscript/`: linked for that medium only. Tablets start at 600px and desktops at 900px, unless the site's `style.minTablet` and `style.minDesktop` parameters say otherwise.
- a folder named after a shortcode, or `shortcodes/` and one in it: left out where no page uses the shortcode.
- `config/` and `mixins/`: put before every file of the same type, for colours and other variables.

Files come in the order of their names. One with a further `.tpl` extension, such as `main.scss.tpl`, is a template that gets the site.

### What PostCSS leaves alone

List tags, classes and ids that only scripts add in a `postcss-whitelist.json` in the site, in the form of Hugo's `hugo_stats.json`, or their rules are dropped. [The example site](exampleSite/postcss-whitelist.json) has one.

`contrast(#fbf3db)` becomes black or white, whichever is easier to read on the colour. It takes colours as `#rrggbb` only.
