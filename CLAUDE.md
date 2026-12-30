# CLAUDE.md

This repository is `RT-Extension-ClickToCopy`, a plugin for **Request Tracker (RT) 6.0**. Text in
RT's web UI matching a regex from `$ClickToCopyPatterns` can be copied with a single click. User
documentation lives in the POD of `lib/RT/Extension/ClickToCopy.pm`; `README` is generated from it.

For questions about RT itself use the `rt-docs`, `rt-source` and `rt-extensions` agents in
`.claude/agents/`.

## Architecture

- `lib/RT/Extension/ClickToCopy.pm` registers the JS/CSS and converts the configured patterns to
  JavaScript (`ConvertPattern`, no RT dependency, unit tested). Perl-only syntax is rejected here
  because JavaScript silently misinterprets most of it instead of failing.
- `html/Callbacks/RT-Extension-ClickToCopy/Elements/JavascriptConfig/Data` adds the patterns to
  `RT.Config` and the translatable strings to `RT.I18N.Catalog`, for logged in users only.
- `static/js/rt-extension-clicktocopy.js` wraps matches in `<rt-click-to-copy>` elements.
  - A `MutationObserver` covers everything RT loads through htmx or changes later on.
  - Not a `<span>`: RT styles `div.editable > .value span` with a margin.
  - No `tabindex`: a long history would get a tab stop for every single value.
  - The click handler runs in the capture phase, before the ones of htmx on boosted links.
  - `navigator.clipboard` doesn't exist on plain HTTP, hence the `execCommand` fallback.
  - jGrowl renders HTML, so copied values must be escaped.

## Commands

- `prove -l t/` runs the unit tests, no RT needed.
- `perlcritic --severity 4 lib` and `perltidy` (default settings) are enforced by CI.
- `pod2text lib/RT/Extension/ClickToCopy.pm README` after changing the POD.
- The UI can be tested in the `firefart/requesttracker` image: it contains RT, `DBD::SQLite`,
  `rt-server` and chromium.

## Releasing

Publishing a GitHub release uploads to CPAN (`.github/workflows/publish.yml`); the tag has to match
`$VERSION`. Update `version` in `META.yml` too, and `MANIFEST` when adding files: both are checked
in, because `make install` from a git checkout fails without `META.yml`.
