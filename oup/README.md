# Oxford University Press Template

## Preview

<a href="example/oup.pdf"> <img src="example/oup.png"></a>

This is the LaTeX version. See also the [Typst version](example/oup-typst.pdf).

## Description

Oxford journals (Bioinformatics, NAR and others). Two columns.

Files to copy for LaTeX: `oup.tex`. The [main README](../README.md#how-to-use) has the install steps.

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
| `journal: Name` | Journal name for the page header |
| `corresponding: true` | Set on an author, to name them as the contact |

## Notes

- There is no anonymous version.
- Set an abstract. Without one, the page still shows the "Abstract" heading.

## Typst

- File to copy: `oup.typ`. The properties and options are the same as for LaTeX.
- The layout follows the LaTeX version, but it is not an official file. Check that the publisher accepts a PDF that was not made with LaTeX.
- `article-type: Text` sets the line below the journal name, in Typst only.

## Source

`oup-authoring-template.cls`. Part of TeX Live. No extra file is needed.
