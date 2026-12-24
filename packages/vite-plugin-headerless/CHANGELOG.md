# Changelog

## [0.2.0](https://github.com/Blosharper/headerless/compare/vite-plugin-headerless-v0.1.6...vite-plugin-headerless-v0.2.0) (2026-12-24)


### ⚠ BREAKING CHANGES

* `headerless` and `vite-plugin-headerless` no longer ship a CommonJS build. `require()` of either package needs a Node version that can require ES modules (22.12 or later); use `import` otherwise.

### Features

* ship ESM only and build with tsc on TypeScript 7.1 ([#27](https://github.com/Blosharper/headerless/issues/27)) ([4eb5c69](https://github.com/Blosharper/headerless/commit/4eb5c69cabfabc720de28745f6e3257050358fa2))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * headerless bumped from ^0.2.1 to ^0.3.0

## [0.1.6](https://github.com/Blosharper/headerless/compare/vite-plugin-headerless-v0.1.5...vite-plugin-headerless-v0.1.6) (2026-10-29)


### Bug Fixes

* **vite-plugin:** exclude the package from dependency pre-bundling ([#21](https://github.com/Blosharper/headerless/issues/21)) ([86e0d06](https://github.com/Blosharper/headerless/commit/86e0d06bad0ffb2b929d42db5e9cfa3f05f91414)), closes [#20](https://github.com/Blosharper/headerless/issues/20)

## [0.1.5](https://github.com/Blosharper/headerless/compare/vite-plugin-headerless-v0.1.4...vite-plugin-headerless-v0.1.5) (2026-10-28)


### Bug Fixes

* point package metadata to Blosharper/headerless ([#16](https://github.com/Blosharper/headerless/issues/16)) ([6031c8d](https://github.com/Blosharper/headerless/commit/6031c8d72726eb2e82bc8ae63be8207e0bc47b97))


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * headerless bumped from ^0.2.0 to ^0.2.1

## [0.1.4](https://github.com/Blosharper/headerless/compare/vite-plugin-headerless-v0.1.3...vite-plugin-headerless-v0.1.4) (2026-08-23)


### Dependencies

* The following workspace dependencies were updated
  * dependencies
    * headerless bumped from ^0.1.3 to ^0.2.0
