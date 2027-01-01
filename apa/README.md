# APA 7th edition Template

## Preview

<a href="example/apa.pdf"> <img src="example/apa.png"></a>

This is the LaTeX version. See also the [Typst version](example/apa-typst.pdf).

## Description

Papers in APA style, for journals and for students. One or two columns.

Files to copy for LaTeX: `apa.tex`. The [main README](../README.md#how-to-use) has the install steps.

## Sample YAML Setup

Place the following at the top of your markdown file:

```
---
title: Your Awesome Academic Title
abstract: Lorem markdownum corpus. Date vastarumque artis a incepto Quodsi,
  pressit diversaque tersit excita. Ponti posset quo atro. Ama ungues quo via
  quaerenti culmine haesit moenibus iugum, pluribus flumina ingens.
keywords: [first keyword, second keyword]
authors:
  - name: Leonardo V. Castorina
    affiliation: School of Informatics
    institution: University of Edinburgh
    email: justanemail@domain.ext
    address: Edinburgh
    corresponding: true
  - name: Coauthor
    affiliation: Affiliation
    institution: Institution
    email: coauthor@example.com
    address: Address
reference-section-title: References
---
```

## Options

| Property | Effect |
| --- | --- |
| `mode: man` | Double-spaced manuscript. This is the default |
| `mode: stu` | Student paper. Also set `course`, `professor` and `date` |
| `mode: jou` | Journal article in two columns |
| `mode: doc` | Plain single-spaced document |
| `running-title`, `running-authors` | Text for the page headers |
| `author-note: Text` | Text for the author note |
| `submission: true` | Hide the authors for review |
| `corresponding: true` | Set on an author, to name them as the contact |

## Notes

- For APA citations, add `--csl=apa.csl` to the export. The file is in the [CSL repository](https://github.com/citation-style-language/styles).

## Typst

- File to copy: `apa.typ`. The properties and options are the same as for LaTeX.
- The layout follows the LaTeX version, but it is not an official file. Check that the publisher accepts a PDF that was not made with LaTeX.

## Source

`apa7.cls`. Part of TeX Live. No extra file is needed.
