# American Chemical Society Template

## Preview

<a href="example/acs.pdf"> <img src="example/acs.png"></a>

This is the LaTeX version. See also the [Typst version](example/acs-typst.pdf).

## Description

ACS journals. One or two columns.

Files to copy for LaTeX: `acs.tex`. The [main README](../README.md#how-to-use) has the install steps.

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
| `journal: jacsat` | ACS code of the journal. The [achemso manual](https://ctan.org/pkg/achemso) lists them |
| `manuscript: true` | Double-spaced layout for submission. The default is two columns |
| `article-type` | `article`, `communication`, `letter`, `note`, `review` or `suppinfo` |
| `corresponding: true` | Set on an author, to name them as the contact |

## Notes

- There is no anonymous version.

## Typst

- File to copy: `acs.typ`. The properties and options are the same as for LaTeX.
- The layout follows the LaTeX version, but it is not an official file. Check that the publisher accepts a PDF that was not made with LaTeX.
- `journal` and `article-type` have no effect in Typst.

## Source

`achemso.cls`. Part of TeX Live. No extra file is needed.
