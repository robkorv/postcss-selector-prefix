# [PostCSS Selector Prefix](https://github.com/robkorv/postcss-selector-prefix)

[![NPM version](https://badge.fury.io/js/postcss-selector-prefix.svg)](https://npmjs.org/package/postcss-selector-prefix) [![ci](https://github.com/robkorv/postcss-selector-prefix/actions/workflows/ci.yml/badge.svg?branch=master&event=push)](https://github.com/robkorv/postcss-selector-prefix/actions/workflows/ci.yml)

[PostCSS](https://github.com/postcss/postcss) plugin to add a selector prefix to all selectors.

> [!WARNING]
> **This package is deprecated.** Use [postcss-prefix-selector](https://github.com/RadValentin/postcss-prefix-selector) instead. This repository will be archived, see [#73](https://github.com/robkorv/postcss-selector-prefix/issues/73).

## Migrating to postcss-prefix-selector

postcss-prefix-selector with the `transform` below gives the same output as this plugin:

```js
const prefixer = require("postcss-prefix-selector");

postcss([
  prefixer({
    prefix: "#prefix",
    transform(prefix, selector) {
      // body.x, html.x and html.body.x become #prefix.x
      selector = selector.replace(/^html\.body\.|^html\.|^body\./, prefix + ".");
      // body, html and :root become #prefix
      if (/^(body|html|:root)$/.test(selector)) return prefix;
      // leave selectors that already start with the prefix alone
      if (selector.startsWith(prefix)) return selector;
      return prefix + " " + selector;
    },
  }),
]);
```

Without the `transform`, postcss-prefix-selector adds the prefix again to selectors that already start with it, and turns `html.body.x` into `#prefix.#prefix.x`.

Two differences remain:

- Rules inside vendor-prefixed keyframes (`@-webkit-keyframes` and similar) are left alone. This plugin prefixed them, which broke the animation.
- postcss-prefix-selector 2.2.1 throws a `TypeError` instead of the `CssSyntaxError` when the CSS can't be parsed, and it throws before `process()` returns a promise. Call `process()` inside a promise chain, for example `Promise.resolve().then(() => postcss([...]).process(css))`, if you catch syntax errors with `.catch()`.


```css
/* Input example */
html {
  font-family: sans-serif;
  -webkit-text-size-adjust: 100%;
  -ms-text-size-adjust: 100%;
}
body {
  margin: 0;
}
article,
aside,
details,
figcaption,
figure,
footer,
header,
hgroup,
main,
menu,
nav,
section,
summary {
  display: block;
}
```

```css
/* Output example */
#pefix {
  font-family: sans-serif;
  -webkit-text-size-adjust: 100%;
  -ms-text-size-adjust: 100%;
}
#pefix {
  margin: 0;
}
#pefix article,
#pefix aside,
#pefix details,
#pefix figcaption,
#pefix figure,
#pefix footer,
#pefix header,
#pefix hgroup,
#pefix main,
#pefix menu,
#pefix nav,
#pefix section,
#pefix summary {
  display: block;
}
```

## Usage

```js
postcss([require("postcss-selector-prefix")("#prefix")]);
```
