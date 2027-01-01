# Obsidian Pandoc Templates

<div align="center">
  <img src="img/intro.png"><br>
</div>

A repository for templates. Geared for Pandoc and Obsidian. 

Older versions of the Dissertation and NeurIPS templates are natively included in the following Obsidian plugins:

- [Obsidian Enhancing Export](https://github.com/mokeyish/obsidian-enhancing-export/)

## Templates

Each README shows a preview, the YAML setup and the options.

| Template | Layout | LaTeX files | Typst file |
| --- | --- | --- | --- |
| [Dissertation](dissertation/README.md) | One column | `dissertation.tex` | `dissertation.typ` |
| [NeurIPS 2026](neurips/README.md) | One column | `neurips.tex`, `neurips_2026.sty` | `neurips.typ` |
| [ICML 2027](icml/README.md) | Two columns | `icml.tex`, `icml2027.sty`, `icml2027.bst` | `icml.typ` |
| [ICLR 2027](iclr/README.md) | One column | `iclr.tex`, `iclr2027_conference.sty`, `iclr2027_conference.bst` | `iclr.typ` |
| [IEEE](ieee/README.md) | Two columns | `ieee.tex` | `ieee.typ` |
| [ACM](acm/README.md) | Two columns | `acm.tex` | `acm.typ` |
| [Springer LNCS](lncs/README.md) | One column | `lncs.tex` | `lncs.typ` |
| [Elsevier](elsevier/README.md) | One or two columns | `elsevier.tex` | `elsevier.typ` |
| [Oxford University Press](oup/README.md) | Two columns | `oup.tex` | `oup.typ` |
| [bioRxiv](biorxiv/README.md) | Two columns | `biorxiv.tex`, `rxiv_maker_style.cls`, `rxiv_maker_style.bst` | `biorxiv.typ` |
| [eLife](elife/README.md) | One column | `elife.tex`, `elife.cls`, `vancouver-elife.bst` | `elife.typ` |
| [PLOS](plos/README.md) | One column | `plos.tex`, `plos2025.bst` | `plos.typ` |
| [American Chemical Society](acs/README.md) | One or two columns | `acs.tex` | `acs.typ` |
| [APA 7th edition](apa/README.md) | One or two columns | `apa.tex` | `apa.typ` |

All templates are tested with pandoc 3.7.0.2, TeX Live 2026 and Typst 0.15.1.

Each template has a LaTeX version and a Typst version, with the same properties. Typst is one small program and exports faster. The conferences and journals give out LaTeX files, so use LaTeX if they ask for it.

## Why Templates? 

I wanted an easy way to produce graphically-pleasing academic documents from my Obsidian notes.

Obsidian (+pandoc) is easy to use, can handle LaTeX-style citations, figure references, and export to `.tex`, `.pdf`, `.bib` and so on.  

## How to use?

### Complete Set Up

A step-by-step guide is available here: [Obsidian Tutorial for Academic Writing](https://betterhumans.pub/obsidian-tutorial-for-academic-writing-87b038060522)

It will guide you through syncing Zotero and Obsidian, setting up Pandoc, and referencing figures and citations. 

### Install

You do this once. The templates then work in the terminal and in Obsidian.

Clone this repository, then run this in its folder (macOS and Linux):

```bash
TEMPLATES="$HOME/.local/share/pandoc/templates"
TEXMF="$(kpsewhich -var-value TEXMFHOME)"
mkdir -p "$TEMPLATES" "$TEXMF/tex/latex" "$TEXMF/bibtex/bst"
cp */*.tex */*.typ "$TEMPLATES"
cp */*.sty */*.cls "$TEXMF/tex/latex"
cp */*.bst "$TEXMF/bibtex/bst"
```

For Typst, install [Typst](https://github.com/typst/typst#installation). Only the `.typ` files are then needed.

If `pandoc --version` shows another user data directory, use the `templates` folder in that directory.

### Terminal

With LaTeX:

```
pandoc note.md --template=icml.tex --citeproc --bibliography=library.bib --number-sections -o note.pdf
```

With Typst:

```
pandoc note.md --template=icml.typ --pdf-engine=typst --citeproc --bibliography=library.bib --number-sections -o note.pdf
```

Two limits of pandoc 3.7 with Typst:

- It does not use `--resource-path` for images. If your images are in another folder, also add `--extract-media=media`.
- It writes some math symbols with names that Typst 0.14 removed. The templates add the common ones back, such as `\cap`, `\otimes` and `\langle`. Some rare ones still stop the export, such as `\circledcirc`.

### Obsidian Enhancing Export

If the export dialog has the option `Made with`, the plugin includes these templates in both formats. Choose the format `PDF` and then a template.

Older versions only include older LaTeX templates. To use a template from this repository there:

1. In the plugin settings, add a new export that uses the PDF template.
2. Set `Latex Template` to `None`.
3. Set the extra arguments to `--pdf-engine=pdflatex --template=icml.tex`, with the name of your template.

For citations, also add `--citeproc --bibliography="/path/to/your/library.bib"`.

If you need more guidance, look into Section 4 of the [Obsidian Tutorial for Academic Writing](https://betterhumans.pub/obsidian-tutorial-for-academic-writing-87b038060522) . 

## Credits

The Typst templates are separate files written for pandoc, not copies of Typst packages. Some layout values, such as margins and font sizes, come from these packages:

- [bloated-neurips](https://typst.app/universe/package/bloated-neurips), [lucky-icml](https://typst.app/universe/package/lucky-icml) and [clear-iclr](https://typst.app/universe/package/clear-iclr) by Daniel Bershatsky (MIT)
- [charged-ieee](https://typst.app/universe/package/charged-ieee) by Typst (MIT-0)
- [fine-lncs](https://typst.app/universe/package/fine-lncs) by Johannes Zottele (MIT)
- [preprintx](https://typst.app/universe/package/preprintx) by Jonathan Skaza (MIT)

All templates use parts of the default templates of [pandoc](https://github.com/jgm/pandoc-templates) by John MacFarlane. The dissertation follows [Eisvogel](https://github.com/Wandmalfarbe/pandoc-latex-template) by Pascal Wagler.

## Contributing

Do you have a Pandoc Template? Open a pull request! 

Templates should be added in the following formats:

```
TemplateName/
├─ example/
│  ├─ TemplateName.md
│  ├─ TemplateName.pdf
│  ├─ TemplateName.png
├─ TemplateName.tex
├─ TemplateName.typ
├─ TemplateName.sty
├─ README.md
├─ LICENSE
```

The `README.md` file should contain a description of the template.

The `example` folder should contain the markdown `.md` file used to generate the folder and the output PDF `.pdf` file generated. 

`example.png` is a preview of the template, typically the first few pages of the PDF. Use the following [ImageMagick](https://imagemagick.org) command:

```
convert example.pdf +append -alpha remove -alpha off example.png
```

You may include additional files such as image (sparingly) and `.bib` files.  


### Can I use this repository for my plugin? 

Yes, please open a pull request so we can keep track of the plugins and add you to the list above.