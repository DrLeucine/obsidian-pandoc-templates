# bioRxiv Template

## Preview

<a href="example/biorxiv.pdf"> <img src="example/biorxiv.png"></a>

This is the LaTeX version. See also the [Typst version](example/biorxiv-typst.pdf).

## Description

Preprints for bioRxiv. Two columns.

Files to copy for LaTeX: `biorxiv.tex`, `rxiv_maker_style.cls`, `rxiv_maker_style.bst`. The [main README](../README.md#how-to-use) has the install steps.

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
| `running-title` | Short title for the page footer |
| `corresponding: true` | Set on an author, to name them as the contact |

## Notes

- There is no anonymous version.

## Typst

- File to copy: `biorxiv.typ`. The properties and options are the same as for LaTeX.
- The layout follows the LaTeX version, but it is not an official file. Check that the publisher accepts a PDF that was not made with LaTeX.

## Source

`rxiv_maker_style.cls` and `rxiv_maker_style.bst` are from [HenriquesLab/rxiv-maker](https://github.com/HenriquesLab/rxiv-maker), unmodified. MIT, see [LICENSE](LICENSE).
