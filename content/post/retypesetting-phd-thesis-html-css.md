---
title: "Typesetting complex markdown documents without LaTeX"
date: 2026-12-20
draft: true
---

<!-- Working draft. Visible TODO markers identify missing content or decisions. Target: content/post/retypesetting-phd-thesis-html-css.md. -->

Back in 2018, I was sufficiently annoyed with LaTeX that I decided to write my own typesetting engine.

As one does.

The idea being simple enough. Instead of having a Turing-complete language like TeX, take HTML+CSS as the input, and produce a PDF that looks just as good as something typeset with LaTeX. For writing ergonomics, I envisioned using a Markdown preprocessor to simplify HTML editing.

After a few months of work, I had a prototype that could produce fairly respectable-looking documents. It was written in Rust, built on top of a few Servo modules, which handled the nitty-gritty of HTML parsing and the CSS cascade.

Then I started my PhD, ran out of time to work on a typesetting engine, and spent the next few years again writing all my documents in LaTeX.

Including my PhD thesis.

This year, after having finished my PhD, I finally picked up this project again. With the help of LLMs, I made considerably more progress than I had originally anticipated and it grew into a quite respectable typesetting program. I named it "Umbruch". Eventually, I started wondering whether Umbruch was good enough to typeset the very document that had kept me from working on it.

My thesis is 190 pages long, contains well over a thousand equations, dozens of figures, tables, footnotes, a bibliography and hundreds of cross-references. A sort of final boss for a typesetting engine.

**Could I convert my LaTeX thesis to Markdown and then convert that back into a print-ready book, using nothing but HTML and CSS for the typesetting, and get something that looks as good as the original?**

Let's find out.

## Retypesetting my PhD thesis using HTML and CSS instead of LaTeX

The print pipeline is:

```
chapters/*.md → Pandoc → thesis.html → Umbruch + thesis.css → thesis.pdf
```

`build.py` (about 180 lines) concatenates all chapters into one document, so that numbering and the bibliography run across the whole book. It runs Pandoc twice, converts the math, adds the front matter and contents, and calls Umbruch. Pass one only collects labels and headings. Pass two renders the book with all references resolved, so a reference can point to a later chapter.

All comparisons with the published PDF were made by looking at page images and comparing page numbers, equation numbers and extracted text. There was no page-by-page review.

The published edition is 170 × 240 mm, set in STIX Two Text 11/13.6 pt. With the current build the first four chapters start on the same pages as in the published PDF (1, 11, 33, 59). The later ones are two to four pages early, and the book has 179 pages against 190.

> **TODO:** Add two or three side-by-side page comparisons here, with captions saying what to look at. The report supplies numbers, but no images or page-specific discussion have been provided.

## Preparing the input HTML

A few quirks in preparing the input HTML matter here.

### Math

Pandoc's MathML sets display equations in text style (sums with side limits, small integrals), and its plain-text fallback warns "Could not convert TeX math" for dozens of equations. `build.py` now has Pandoc output the TeX (`--mathjax`, which leaves `<span class="math">` elements). It converts every span with the Python package math-core, which keeps display style. With the required macros and control-space handling, all 1,300-odd equations convert without errors.

> **TODO:** Add one concrete equation as a before/after example and explain why display style matters visually. The report states the result but does not identify a specific equation to show.

### Footnotes

`notes.lua` runs after citeproc and turns notes into `<span class="footnote">` elements, which Umbruch can place with `float: footnote`. The stylesheet limits the `@footnote` area to 32% of the page and resets the counter per chapter.

> **TODO:** Add a page showing footnotes and explain any placement problems in your own words. If performance belongs in the post, add the measured float/footnote slowdown; the report has numbers but no narrative explanation.

### Figures

Only SVG, PNG and JPEG, and only files below the HTML file's own directory. A missing image gives no warning, so figures were silently missing at first. `build.py` copies them next to the HTML.

SVGs with `width="100%"` have no size of their own. Two figures get a width from `SIZE_FRACTION`, taken from the published edition. All others get their stated size converted from px to pt.

> **TODO:** Add a concrete figure example and show what went wrong before its path or size was fixed.

> **TODO:** Decide whether to include a fourth example about wrapping tables and captions because Umbruch ignores `break-inside: avoid` on the `<table>`. The current draft keeps the preparation section to three examples.

## What is different

The output is not identical to the published PDF.

- Line breaks differ in about half of the compared lines, and there is no equivalent of microtype.
- Figure placement follows Umbruch's float rules, not LaTeX's. The book is 11 pages shorter than the original (179 against 190). I have not traced all of it, but spacing set by eye and the bibliography (20 pages against 22) contribute.
- Headings: the CSS asks for Noto Sans, but the PDF embeds TeX Gyre Heros, so the fallback was used and the woff2 files were not. This happens to match the published edition's sans font, but it is not what the stylesheet says.
- Capitalisation in some bibliography titles follows the BibTeX file, and the cover and logos are not reproduced.

> **TODO:** Decide whether to mention the known equation-numbering error. If included, explain it as an actual error rather than a stylistic difference, without turning the post into a discussion of Markdown-source quirks.

> **TODO:** Add your assessment of these differences. You said they do not necessarily make Umbruch worse than LaTeX, but the existing material does not yet explain which differences you consider acceptable, which are simply different, and which you want to fix.

## What this shows

> **TODO:** Write the conclusion in your own words: what the thesis demonstrates about Umbruch's ability to produce high-quality output, which input-HTML preparations mattered most, and what remains to be done. The current fragments and report do not contain a final assessment.

> **TODO:** Add a public link to `print/REPORT.md` or the relevant repository branch for readers who want the build details.
