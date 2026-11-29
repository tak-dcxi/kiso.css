# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.5] - 2026-11-29

### Added

- `box-sizing: border-box` is now applied to `::backdrop` and `::details-content`. The universal selector does not match pseudo-elements, so they previously stayed `content-box`.
- `text-wrap-mode` is reset on `<pre>` in print media so that long lines wrap instead of being cut off.

### Changed

- `<time>` now uses `text-autospace: ideograph-alpha`, which keeps the spacing between ideographs and letters while leaving dates such as `2026年11月` without spaces. Browsers that do not support the value fall back to `no-autospace`.
- The `color` reset on `<a>` and form controls is now applied only when `forced-colors` is `none`, so system colors are preserved in forced colors mode.

### Fixed

- A `<dialog popover>` opened with `showModal()` or `show()` is no longer hidden by the rule that hides closed popovers.
- Removed the non-existent `kiso.min.css` from the `files` field of `package.json`.
