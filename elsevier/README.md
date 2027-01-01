# Elsevier Template

## Preview

<a href="example/elsevier.pdf"> <img src="example/elsevier.png"></a>

This is the LaTeX version. See also the [Typst version](example/elsevier-typst.pdf).

## Description

Elsevier journals. One or two columns.

Files to copy for LaTeX: `elsevier.tex`. The [main README](../README.md#how-to-use) has the install steps.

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
journal: Journal Name
reference-section-title: References
---
```

## Options

| Property | Effect |
| --- | --- |
| `journal: Name` | Journal name for the footer of the first page. Only the Typst version prints it: Elsevier removed this line from its LaTeX class |
| `twocolumn: true` | Two-column layout. The default is one column |
| `submission: true` | Anonymous version with line numbers for review |
| `corresponding: true` | Set on an author, to name them as the contact |

## Typst

- File to copy: `elsevier.typ`. The properties and options are the same as for LaTeX.
- The layout follows the LaTeX version, but it is not an official file. Check that the publisher accepts a PDF that was not made with LaTeX.

## Source

`elsarticle.cls`. Part of TeX Live. No extra file is needed.
