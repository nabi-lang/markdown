# Changelog

All notable changes to this package. Versions follow semver, independent of the Nabi toolchain.

## 0.3.0 (2026-12-11)

- CommonMark 0.31.2: a new parser passes 647 of the 652 spec examples
  (the 5 left percent-encode non-ASCII link destinations, which this
  package keeps as written). The spec suite runs as a test.
- Setext headings, indented code, link reference definitions and full,
  collapsed and shortcut reference links and images; link titles; email
  autolinks; tabs as the spec counts them.
- Breaking: `render` passes HTML blocks and inline raw HTML through, as
  CommonMark does; text that looks like a tag outside code is now HTML.
  Use `render_untrusted` for input you do not control.
- Links and images write their `title`.

## 0.2.0 (2026-12-10)

- Builds with the Nabi 0.2 series (`toolchain: "0.2"`). Projects on 0.1
  keep resolving the 0.1 releases.

## 0.1.0 (unreleased)

First release.

- `render` converts Markdown to HTML: the main parts of CommonMark plus
  GitHub tables, strikethrough, callouts, footnotes and heading anchors.
- `render_untrusted` for Markdown of unknown origin.
- `Doc`: the HTML, the title and the headings of a page.
- `Options`: map link and image destinations, highlight fenced code through
  a function of your own (no highlighter dependency).
- Helpers `esc`, `strip_tags` and `slug`.
- Needs Nabi 0.1 or later.
