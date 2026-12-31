# Springer LNCS Template

## Preview

<a href="example/lncs.pdf"> <img src="example/lncs.png"></a>

This is the LaTeX version. See also the [Typst version](example/lncs-typst.pdf).

## Description

Springer Lecture Notes in Computer Science (ECCV, MICCAI, ECML and others). One column.

Files to copy for LaTeX: `lncs.tex`. The [main README](../README.md#how-to-use) has the install steps.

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
| `corresponding: true` | Set on an author, to name them as the contact |

## Typst

- File to copy: `lncs.typ`. The properties and options are the same as for LaTeX.
- The layout follows the LaTeX version, but it is not an official file. Check that the publisher accepts a PDF that was not made with LaTeX.

## Source

`llncs.cls`. Part of TeX Live. No extra file is needed.
