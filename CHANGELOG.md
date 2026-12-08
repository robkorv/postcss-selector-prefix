## 5.0.8 - Deprecated in favour of postcss-prefix-selector

- [#73](https://github.com/robkorv/postcss-selector-prefix/issues/73) This package is deprecated. Use [postcss-prefix-selector](https://github.com/RadValentin/postcss-prefix-selector) instead. The README has a migration guide with a `transform` that gives the same output.
- [#74](https://github.com/robkorv/postcss-selector-prefix/pull/74) Bumps cross-spawn from 7.0.6 to 7.1.2.
- Dependencies update with `npm update`.

## 5.0.7 - Fix `:root` prefixing, dependencies update

- [#58](https://github.com/robkorv/postcss-selector-prefix/issues/58) `:root` is now replaced by the prefix, same as `body` and `html`, instead of becoming a never-matching `#prefix :root`.
- [#70](https://github.com/robkorv/postcss-selector-prefix/pull/70) Bumps js-yaml from 4.3.1 to 4.3.2.
- [#71](https://github.com/robkorv/postcss-selector-prefix/pull/71) Bumps source-map-js from 1.2.1 to 1.2.2.
- [#72](https://github.com/robkorv/postcss-selector-prefix/pull/72) Bumps brace-expansion from 1.1.18 to 1.1.21.
- Dependencies update with `npm update`.

## 5.0.6 - Dependencies update

- [#68](https://github.com/robkorv/postcss-selector-prefix/pull/68) Bumps postcss from 8.5.18 to 8.5.23.
- [#67](https://github.com/robkorv/postcss-selector-prefix/pull/67) Bumps js-yaml from 4.3.0 to 4.3.1.
- Dependencies update with `npm update`.

## 5.0.5 - Dependencies update

- [#66](https://github.com/robkorv/postcss-selector-prefix/pull/66) Bumps postcss from 8.5.16 to 8.5.18.
- [#65](https://github.com/robkorv/postcss-selector-prefix/pull/65) Bumps brace-expansion from 1.1.15 to 1.1.16.

## 5.0.4 - Dependencies update, node 18 EOL removed, node 26 added

- Removed node 18 (EOL) from CI, added node 26.
- [#64](https://github.com/robkorv/postcss-selector-prefix/pull/64) Bumps postcss from 8.5.8 to 8.5.10.
- [#63](https://github.com/robkorv/postcss-selector-prefix/pull/63) Bumps js-yaml from 4.1.1 to 4.3.0.
- Dependencies update with `npm update`.

## 5.0.3 - Dependencies update, following flatted vulnerability alerts

- [#62](https://github.com/robkorv/postcss-selector-prefix/pull/62) Bumps flatted from 3.3.4 to 3.4.2.
- Dependencies update with `npm update`.

## 5.0.2 - Dependencies update, following minimatch vulnerability alerts

- [#60](https://github.com/robkorv/postcss-selector-prefix/pull/60) Bump minimatch from 3.1.2 to 3.1.5
- Dependencies update with `npm update`.
- Added node v24 to test run.
- Updated github actions dependencies.

## 5.0.1 - Fix Cannot find module 'escape-string-regexp'

- [#56](https://github.com/robkorv/postcss-selector-prefix/issues/56) fixed "Error: Cannot find module 'escape-string-regexp' when using this package"

## 5.0.0 - Upgrade to postcss 8, refactored code to current plugin boilerplate

- refactored code to match the current [plugin boilerplate](https://github.com/postcss/postcss-plugin-boilerplate/tree/3.0.0).
- dependencies update.
- use gh-actions instead of travis for running tests.

## 4.0.0 - Node 4 support dropped, Upgrade to postcss 7, refactored code to current plugin boilerplate

- [#15](https://github.com/robkorv/postcss-selector-prefix/issues/15) main and developer dependencies upgraded to last major versions.
- Refactored code to match the current [plugin boilerplate](https://github.com/postcss/postcss-plugin-boilerplate).
- [Eslint dropped support for node 4](https://github.com/eslint/eslint/issues/10052).

## 3.0.1 - Dev dependencies update

- [#13](https://github.com/robkorv/postcss-selector-prefix/issues/13) developer dependencies updated following a vulnerability report.
- fixed links in 2.1.0 changelog lines.

## 3.0.0 - Dependencies update, node 0.12 support dropped

- dependencies update.
- [postcss 6 dropped support for node 0.12](https://github.com/postcss/postcss/releases/tag/6.0.0).

## 2.1.0 - keyframes fix and examples

- [#8](https://github.com/robkorv/postcss-selector-prefix/pull/8) don't touch `@keyframes children` (contributed by @Dangoo).
- [#9](https://github.com/robkorv/postcss-selector-prefix/issues/9) simple [example page](http://robkorv.nl/postcss-selector-prefix/).

## 2.0.0 - Combinator selector replacement, node 0.10 support dropped

- combinator selectors that can't be prefixed with the prefix are replaced with the prefix.
- dependencies update.
- [postcss 5 dropped support for node 0.10](https://github.com/postcss/postcss/releases/tag/5.0.0).

## 1.0.1 - Fix for node 0.10 & 0.12

- fixed TypeError: Object has no method 'includes'.

## 1.0.0 - Initial release

- PostCSS plugin to add a selector prefix to all selectors.
