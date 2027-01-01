# eLife Template

## Preview

<a href="example/elife.pdf"> <img src="example/elife.png"></a>

This is the LaTeX version. See also the [Typst version](example/elife-typst.pdf).

## Description

eLife papers. One column.

Files to copy for LaTeX: `elife.tex`, `elife.cls`, `vancouver-elife.bst`. The [main README](../README.md#how-to-use) has the install steps.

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
| `submission: true` | Line numbers for review. The authors stay visible |
| `corresponding: true` | Set on an author, to name them as the contact |

## Notes

- There is no anonymous version.

## Typst

- File to copy: `elife.typ`. The properties and options are the same as for LaTeX.
- The layout follows the LaTeX version, but it is not an official file. Check that the publisher accepts a PDF that was not made with LaTeX.

## Source

`elife.cls` and `vancouver-elife.bst` are the official files from [elifesciences.org](https://elifesciences.org), unmodified.
