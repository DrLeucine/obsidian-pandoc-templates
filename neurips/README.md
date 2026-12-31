# NeurIPS 2026 Template

## Preview

<a href="example/neurips.pdf"> <img src="example/neurips.png"></a>

This is the LaTeX version. See also the [Typst version](example/neurips-typst.pdf).

## Description

NeurIPS conference papers. One column.

Files to copy for LaTeX: `neurips.tex`, `neurips_2026.sty`. The [main README](../README.md#how-to-use) has the install steps.

## Sample YAML Setup

Place the following at the top of your markdown file:

```
---
title: Your Awesome Academic Title
abstract: Lorem markdownum corpus. Date vastarumque artis a incepto Quodsi,
  pressit diversaque tersit excita. Ponti posset quo atro. Ama ungues quo via
  quaerenti culmine haesit moenibus iugum, pluribus flumina ingens.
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
| `submission: true` | Anonymous version for review |
| `final: true` | Camera-ready version |

## Notes

- Without an option, the paper is a preprint. The footer of the first page then reads "Preprint."

## Typst

- File to copy: `neurips.typ`. The properties and options are the same as for LaTeX.
- The layout follows the LaTeX version, but it is not an official file. Check that the publisher accepts a PDF that was not made with LaTeX.

## Source

`neurips_2026.sty` is the official file from [neurips.cc](https://neurips.cc), unmodified. See [LICENSE](LICENSE).
