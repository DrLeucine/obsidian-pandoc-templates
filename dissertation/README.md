# Dissertation Template

## Preview

<a href="example/dissertation.pdf"> <img src="example/dissertation.png"></a>

This is the LaTeX version. See also the [Typst version](example/dissertation-typst.pdf).

## Description

Dissertation template modified from the Eisvogel template. 

## Sample YAML Setup

Place the following at the top of your markdown file:

```
---
title: Your Awesome Academic Title
abstract: Lorem markdownum corpus. Date vastarumque artis a incepto Quodsi,
  pressit diversaque tersit excita. Ponti posset quo atro. Ama ungues quo via
  quaerenti culmine haesit moenibus iugum, pluribus flumina ingens.
author: Leonardo V. Castorina
acknowledgements: I would like to thank my dog Data.
declaration: I declare that this thesis was composed by myself, that the work
  contained herein is my own except where explicitly stated otherwise in the
  text, and that this work has not been submitted for any other degree
  or professional qualification except as specified.
text1: Doctor of Philosophy
text2: School of Informatics
text3: University of Edinburgh
text4: 2023
titlepage-logo: logo.pdf
link-citations: true
reference-section-title: References
---
```

If you remove `acknowledgements` or `declaration`, the export leaves out that page. If you remove `abstract`, the page shows a reminder to set it.

`text1`, `text2`, `text3`, `text4` are text lines that appear after the logo in the cover page.

`titlepage-logo` adds a logo to the cover page. You can leave it out. Set it in one of these ways:

- `titlepage-logo: logo.png` for a file next to the note.
- `titlepage-logo: "![](logo.png)"` for a file in the attachments folder of your Obsidian vault.

`logo-width: 50mm` changes the size. The default is 35 mm. The crest in the example belongs to the University of Edinburgh, so use your own logo.

## Options

| Property | Effect |
| --- | --- |
| `authors` | List of authors, as in the paper templates. You can use it in place of `author` |
| `numbersections: true` | Numbered sections |
| `book: true` | Book layout with chapters. Export with `--top-level-division=chapter` |
| `toc-title: Text` | Title of the table of contents |
| `lof: true`, `lot: true` | List of figures, list of tables |

## Typst

- File to copy: `dissertation.typ`. The properties and options are the same as for LaTeX.
- If you remove `abstract`, the Typst version leaves out that page.
- With `book: true`, each chapter starts on a new page. Typst does not need `--top-level-division=chapter`.
