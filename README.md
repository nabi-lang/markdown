# markdown

[![CI](https://github.com/nabi-lang/markdown/actions/workflows/ci.yml/badge.svg)](https://github.com/nabi-lang/markdown/actions/workflows/ci.yml) [![packages.nabi-lang.org](https://img.shields.io/github/v/tag/nabi-lang/markdown?label=packages.nabi-lang.org&sort=semver)](https://packages.nabi-lang.org/packages/markdown) [![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)

A Nabi library that converts Markdown to HTML. It follows
[CommonMark 0.31.2](https://spec.commonmark.org/0.31.2/) and adds GitHub's
extensions (tables, strikethrough, callouts, footnotes, heading anchors). It
renders the pages of docs.nabi-lang.org.

The tests run every example of the CommonMark spec: 647 of the 652 pass. The 5
others are links whose destination has non-ASCII text, which stays as written
instead of being percent-encoded, so that a link to `#점--물음표` matches the
heading id. [tests/commonmark/failing.txt](tests/commonmark/failing.txt) lists
them.

## Add it

```sh
nabi add markdown
```

Needs Nabi 0.2 or later.

## Usage

```nabi
use markdown::render;

let doc = render("# Title\n\nBody *emphasis*\n");
println(doc.html);     // <h1 id="title">...Title</h1> ...
println(doc.title);    // Title
```

`render` passes raw HTML through, as CommonMark does. Use `render_untrusted` for
Markdown of unknown origin: raw HTML comes out as text, and a link to a scheme
other than `http`, `https` or `mailto` points to `#`. Pass `Options` to map link
destinations or highlight code blocks. There is no highlighter dependency;
pass one through `Options.code` (pairs well with
[nabi-syntax](https://github.com/nabi-lang/nabi-syntax)).

## Docs

https://docs.nabi-lang.org/packages/markdown/latest

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at
your option.
