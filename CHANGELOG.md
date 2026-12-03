# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

## [1.1.0] — 2026-12-03

### Changed

- Stop sending browser cache headers from the Page set:
  `config.sendCacheHeaders = 1` with `cache_period = 86400` let browsers
  show a page up to 24 hours after an editor changed it. TYPO3 sends
  `Cache-Control: private, no-store` again by default. Behind a proxy or
  CDN, set `config.sendCacheHeadersForSharedCaches = auto` in the site
  package (#14)

### Fixed

- Tell screen readers that a PDF link in the Uploads content element opens
  in a new window: the hidden text of the link now ends with "opens in a new
  window", taken from the new label `contentElements.uploads.opensInNewWindow`
- Keep the URL of every breadcrumb entry in the JSON-LD `BreadcrumbList` but
  the last: since 1.0.1, a shortcut page in the middle of the rootline lost
  its `item` when it pointed to the current page, as the menu marks it as
  current too, and Google rejected the list. Only the last entry goes
  without a URL now, and only when it is the current page (#12)
- Remove the ids from the icon the color mode dropdown copies into its
  toggle: the icon service gives every SVG a random id, so the copy put the
  same id on the page twice once a color mode was chosen (#11)
- Point `aria-labelledby` of the subpages menu at the header only when the
  header is rendered. A hidden header now names the `<nav>` by `aria-label`
  with its text, and a menu without header by the new label
  `contentElements.menuSubpages.navigationLabel` ("Subpages") (#11)
- Make the ids of the card variant of the subpages menu unique per content
  element: two menus on one page that list the same subpage rendered
  `card-headline-u<uid>` and `card-link-u<uid>` twice. The ids now carry the
  content element, e.g. `card-headline-c<element>-u<page>`

## [1.0.1] — 2026-10-09

### Fixed

- Render the breadcrumb as JSON-LD `BreadcrumbList` again: the page layout
  passed a variable that does not exist, and the ViewHelper declared its
  argument as string, which fails on the menu array under Fluid 5. It now
  takes the items of the rootline menu, resolves their links against the
  current request instead of `$_SERVER`, uses `https://schema.org`, and
  escapes `<` and `>` in the JSON
- Render the current page of the breadcrumb without a URL, so the detail
  view of a plugin no longer links its detail page without the record;
  search engines take the URL of the page itself
- Remove the CDATA sections from `<f:comment>` in ten templates. Fluid 5
  no longer strips them, so they commented nothing out and logged a
  deprecation on every render; the HTML comment inside stays

### Changed

- Remove `ext_emconf.php`: TYPO3 14.2+ reads the extension metadata from
  `composer.json` in classic mode as well (#108345), so the version and
  `providesPackages` are declared there now
- Translate the remaining German code comments, the CLI output of
  `sitekit:video:process` with its `meta.yaml` skeleton, and the labels of
  the image debug overlay to English

## [1.0.0] — 2026-07-31

First tagged release. The extension was developed and tested in a small team
before this point and was consumed from its `develop` branch; earlier states
are therefore not covered by version numbers.

### Added

- `ext_emconf.php`, so the extension reports title, description and version in
  the Extension Manager like every other SiteKit package
- German translation for the `mainNavigation` label

### Changed

- Requires TYPO3 `^14.3` and PHP `>=8.4`; support for TYPO3 v13 is dropped
- Requires `oliverthiele/ot-icons ^3.0`
- All language files migrated from XLIFF 1.2 to XLIFF 2.0. Unit identifiers and
  translations are unchanged
- Labels are referenced via translation domain mapping instead of full file
  paths: `ot_sitekitbase.db:` and `frontend.ttc:` replace the verbose
  `LLL:EXT:` references in the TCA, the page TSconfig and the backend previews

### Fixed

- The `mainNavigation` label was referenced by both main menu templates but was
  missing from the language files, so the `aria-label` of the navigation
  rendered empty (contributed by @morange)
- The backend preview for list content elements referenced
  `EXT:ot_sitekitbase/Resouces/…` — a misspelled path that does not exist, so
  the label never resolved
- Six `<source>` texts differed between the English and German language files.
  XLIFF expects them to be identical; the German side is now aligned without
  touching any translation
- Removed the TYPO3 v13 compatibility branch in `GenericPreviewRenderer`, which
  normalised `getRecord()` between array and `RecordInterface`, and two
  redundant `instanceof Folder` checks in `VideoProcessor` that the declared
  return types already guarantee

[Unreleased]: https://github.com/oliverthiele/ot-sitekit-base/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/oliverthiele/ot-sitekit-base/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/oliverthiele/ot-sitekit-base/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/oliverthiele/ot-sitekit-base/releases/tag/v1.0.0
