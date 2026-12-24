# Changelog

## [0.3.0](https://github.com/Blosharper/headerless/compare/headerless-v0.2.1...headerless-v0.3.0) (2026-12-24)


### ⚠ BREAKING CHANGES

* `headerless` and `vite-plugin-headerless` no longer ship a CommonJS build. `require()` of either package needs a Node version that can require ES modules (22.12 or later); use `import` otherwise.

### Features

* ship ESM only and build with tsc on TypeScript 7.1 ([#27](https://github.com/Blosharper/headerless/issues/27)) ([4eb5c69](https://github.com/Blosharper/headerless/commit/4eb5c69cabfabc720de28745f6e3257050358fa2))

## [0.2.1](https://github.com/Blosharper/headerless/compare/headerless-v0.2.0...headerless-v0.2.1) (2026-10-28)


### Bug Fixes

* point package metadata to Blosharper/headerless ([#16](https://github.com/Blosharper/headerless/issues/16)) ([6031c8d](https://github.com/Blosharper/headerless/commit/6031c8d72726eb2e82bc8ae63be8207e0bc47b97))

## [0.2.0](https://github.com/Blosharper/headerless/compare/headerless-v0.1.3...headerless-v0.2.0) (2026-08-23)


### Features

* **core:** add AssetRestorer.release() covering cached and in-flight assemblies ([#10](https://github.com/Blosharper/headerless/issues/10)) ([6e5e49d](https://github.com/Blosharper/headerless/commit/6e5e49d2ffefb75323ba145669ae6d81444027bb)), closes [#1](https://github.com/Blosharper/headerless/issues/1) [#2](https://github.com/Blosharper/headerless/issues/2)
