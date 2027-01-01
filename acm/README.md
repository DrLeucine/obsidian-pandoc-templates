# ACM Template

## Preview

<a href="example/acm.pdf"> <img src="example/acm.png"></a>

This is the LaTeX version. See also the [Typst version](example/acm-typst.pdf).

## Description

ACM conference papers (`sigconf`). Two columns.

Files to copy for LaTeX: `acm.tex`. The [main README](../README.md#how-to-use) has the install steps.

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
    country: UK
  - name: Coauthor
    affiliation: Affiliation
    institution: Institution
    email: coauthor@example.com
    address: Address
    country: Country
reference-section-title: References
---
```

## Options

| Property | Effect |
| --- | --- |
| `submission: true` | Anonymous version for review |
| `final: true` | Camera-ready version |
| `country`, `city` | Set on each author. ACM requires the country |

## Notes

- Without an option, the paper is a preprint.
- For the final version, put the `\setcopyright`, `\acmConference` and `\acmDOI` lines that ACM sends you in `header-includes`.

## Typst

- File to copy: `acm.typ`. The properties and options are the same as for LaTeX.
- The layout follows the LaTeX version, but it is not an official file. Check that the publisher accepts a PDF that was not made with LaTeX.
- `final: true` has no effect in Typst.
- The Typst version leaves out the ACM copyright block.

## Source

`acmart.cls`. Part of TeX Live. No extra file is needed.
