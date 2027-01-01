# IEEE Template

## Preview

<a href="example/ieee.pdf"> <img src="example/ieee.png"></a>

This is the LaTeX version. See also the [Typst version](example/ieee-typst.pdf).

## Description

IEEE conference and journal papers. Two columns.

Files to copy for LaTeX: `ieee.tex`. The [main README](../README.md#how-to-use) has the install steps.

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
| `journal: true` | Journal layout. The default is the conference layout |
| `submission: true` | Anonymous version for review |
| `corresponding: true` | Set on an author, to name them as the contact (journal layout only) |

## Typst

- File to copy: `ieee.typ`. The properties and options are the same as for LaTeX.
- The layout follows the LaTeX version, but it is not an official file. Check that the publisher accepts a PDF that was not made with LaTeX.

## Source

`IEEEtran.cls`. Part of TeX Live. No extra file is needed.
