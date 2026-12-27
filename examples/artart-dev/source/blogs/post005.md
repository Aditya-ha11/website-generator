---
title: Making the URL sanitizer skip pages that cannot be dangerous
slug: url-sanitizer-fast-path
summary: How profiling two HTML parser passes per page led to a fast path in neutralize_dangerous_urls(), and how a second step made pages with ordinary entities such as &amp; and &copy; take it too.
authors:
  - Artin Mobasher
date: 2026-12-27
description: Profiling and speeding up the URL sanitizer in Website Generator with a fast path that skips HTML parsing when no javascript, vbscript or data URL can be present, including pages with benign HTML entities.
type: blog
layout: document
tags:
  - static-site-generators
  - python
  - performance
  - security
---

# Making the URL sanitizer skip pages that cannot be dangerous

In my [previous post](/blog/bilingual-ssg-path-safety-alt-checks/) I wrote about path safety and shared checks in [Website Generator](https://github.com/artart222/website-generator). This one is about a smaller piece of the build: `neutralize_dangerous_urls()` in `packages/wg-core/core/safe_urls.py`, and how I made it cheaper without changing what it protects.

## The bottleneck

Python-Markdown passes link destinations and raw HTML through unchanged, so the build replaces script-capable URLs (`javascript:`, `vbscript:`, `data:text/html` and `data:application/xhtml+xml`) with `#`. Browsers ignore ASCII whitespace and control characters inside a URL scheme and decode character references in attribute values, so the check removes every character up to U+0020 and decodes character references before it reads the scheme.

To do that, `neutralize_dangerous_urls()` parses the HTML with `html.parser` and looks at the URL attributes of each tag. It runs twice per page: once on the HTML that Markdown produces, and once on the final page after template rendering. Almost every page has an `href` or `src`, so almost every page paid for both parses, even when it had no dangerous URL anywhere.

## First step: skip the parse when no dangerous URL can be present

Every dangerous URL contains `javascript:`, `vbscript:` or `data:` once character references are decoded and the ignored characters are removed. Character references need an `&`. So if the HTML has no `&`, and none of those three tokens appears after dropping characters up to U+0020 and lowercasing, no attribute can be dangerous and the parse can be skipped.

That was commit `6494fcc`. On a generated 1,000-post blog, sanitizing the 1,405 HTML outputs once went from about 0.57s to 0.11s, and the full build from about 2.1s to 1.6s (median of 5 runs). The output stayed byte-identical across all 1,418 files.

The limit was the `&`. Pages with `&` always got the full parse, because an entity could be hiding a scheme, for example `&#106;avascript:` or `javascript&colon;`. This site writes `&amp;` in ordinary text, so 5 of its 6 built pages, and 10 of the 11 sanitizer calls in its build, still went through the parser.

## Second step: decode entities instead of giving up on them

Most `&` characters on a real page are harmless: `&amp;`, `&copy;`, `&mdash;`, `&nbsp;`, or a query string such as `?a=1&b=2`. Instead of treating every `&` as suspicious, the fast path now decodes character references with `html.unescape()`, which is much cheaper than parsing, and then does the same token search as before.

Two details decide whether that is sound:

- **Attribute values can be decoded twice.** `HTMLParser` decodes character references in attributes, and the scheme check decodes the value again. So `javascript&colon&semi;` reaches the check as `javascript:`. One decoding pass over the document would turn it into `javascript&colon;` and miss it. The fast path therefore decodes twice at most; the second pass only runs while an `&` is left, which happens for example after `&amp;` becomes `&`.
- **Attribute decoding is slightly stricter than `html.unescape()`.** A named reference without its semicolon is left alone in an attribute when it is not a known name or is followed by `=`. `html.unescape()` may still decode a known prefix, so it decodes at least as much as the parser does in an attribute. It can send harmless HTML to the parser, but it cannot hide a scheme the parser would reveal.

I checked this against the previous code on 2,303 sanitizer inputs recorded from the 1,000-post build and 11 from this site, plus 50,000 random documents with entity-disguised and doubly encoded schemes. Every output matched.

## Results

For the second step I used a generated 1,000-post blog where every post contains `&amp;` and `&copy;`, so the first step could not skip anything:

| | Before `6494fcc` | `6494fcc` | Now |
| --- | --- | --- | --- |
| Sanitizer calls that skipped the parse | 1 of 2,303 | 3 of 2,303 | 2,303 of 2,303 |
| Time spent in the sanitizer during one build | 0.72s | 0.71s | 0.16s |
| Full build (median of 5 runs) | 2.83s | 2.86s | 2.29s |

On this site, 1 of 6 built pages skipped the parse before, and 6 of 6 do now. Counting both passes, 1 of 11 sanitizer calls skipped before and 11 of 11 do now. The output is byte-identical: 1,315 files for the 1,000-post build and 21 for this site.

The remaining sanitizer time is mostly the token search and decoding, not parsing. Pages that really contain `javascript:`, `vbscript:` or `data:`, in plain or encoded form, still get the full parse and the same replacement as before.

## Try it

```bash
git clone https://github.com/artart222/website-generator.git
cd website-generator
python -m venv .venv
source .venv/bin/activate
python scripts/install_editable.py

wg init my-site --starter blog
cd my-site
wg build
wg check
```

The repository is MIT-licensed: [github.com/artart222/website-generator](https://github.com/artart222/website-generator), with documentation in [English](https://github.com/artart222/website-generator/tree/main/docs/en) and [فارسی](https://github.com/artart222/website-generator/tree/main/docs/fa).
