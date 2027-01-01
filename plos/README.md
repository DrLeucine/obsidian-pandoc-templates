# PLOS Template

## Preview

<a href="example/plos.pdf"> <img src="example/plos.png"></a>

This is the LaTeX version. See also the [Typst version](example/plos-typst.pdf).

## Description

PLOS journals. One column.

Files to copy for LaTeX: `plos.tex`, `plos2025.bst`. The [main README](../README.md#how-to-use) has the install steps.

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
| `author-summary: Text` | For the PLOS journals that ask for one |
| `corresponding: true` | Set on an author, to name them as the contact |

## Notes

- There is no anonymous version.
- PLOS wants the figures as separate files. Remove them from the note before you submit.

## Typst

- File to copy: `plos.typ`. The properties and options are the same as for LaTeX.
- The layout follows the LaTeX version, but it is not an official file. Check that the publisher accepts a PDF that was not made with LaTeX.

## Source

The layout follows the official PLOS template 3.8 (April 2026) from [journals.plos.org](https://journals.plos.org). `plos2025.bst` is the official file, unmodified.
