# ICML 2027 Template

## Preview

<a href="example/icml.pdf"> <img src="example/icml.png"></a>

This is the LaTeX version. See also the [Typst version](example/icml-typst.pdf).

## Description

ICML conference papers. Two columns.

Files to copy for LaTeX: `icml.tex`, `icml2027.sty`, `icml2027.bst`. The [main README](../README.md#how-to-use) has the install steps.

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
| `submission: true` | Anonymous version for review |
| `final: true` | Camera-ready version |
| `corresponding: true` | Set on an author, to name them as the contact |

## Notes

- Without an option, the paper is a preprint.

## Typst

- File to copy: `icml.typ`. The properties and options are the same as for LaTeX.
- The layout follows the LaTeX version, but it is not an official file. Check that the publisher accepts a PDF that was not made with LaTeX.

## Source

`icml2027.sty` and `icml2027.bst` are the official files from [icml.cc](https://icml.cc), unmodified.
