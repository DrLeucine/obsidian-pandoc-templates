<h1 align="center">Obsidian Pandoc Templates</h1>

<p align="center">
  <b>Write one note in Obsidian. Export it as a paper for 14 venues.</b>
</p>

<p align="center">
  <a href="#templates">Templates</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#obsidian">Obsidian</a> ·
  <a href="#contributing">Contributing</a> ·
  <a href="https://buymeacoffee.com/drleucine">Buy me a coffee</a>
</p>

<p align="center">
  <img src="img/hero.gif" alt="One Markdown note, shown as a paper in each of the 14 templates">
</p>

- **Your notes stay Markdown.** Citations, equations, figures, tables and footnotes go into the paper.
- **Change the venue with one word.** All templates read the same properties for title, authors and abstract.
- **LaTeX or Typst.** Every template has both versions. Typst is one small program and exports faster. The conferences and journals give out LaTeX files, so use LaTeX if they ask for it.

## Templates

Click a template for its options and an example. All pictures come from the same note, [`demo/lorenz.md`](demo/lorenz.md).

### Conferences

<table>
  <tr>
    <td align="center" width="33%">
      <a href="neurips/README.md"><img src="img/neurips.png" width="240" alt="A page made with the NeurIPS 2026 template"></a><br>
      <b><a href="neurips/README.md">NeurIPS 2026</a></b><br>One column
    </td>
    <td align="center" width="33%">
      <a href="icml/README.md"><img src="img/icml.png" width="240" alt="A page made with the ICML 2027 template"></a><br>
      <b><a href="icml/README.md">ICML 2027</a></b><br>Two columns
    </td>
    <td align="center" width="33%">
      <a href="iclr/README.md"><img src="img/iclr.png" width="240" alt="A page made with the ICLR 2027 template"></a><br>
      <b><a href="iclr/README.md">ICLR 2027</a></b><br>One column
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="ieee/README.md"><img src="img/ieee.png" width="240" alt="A page made with the IEEE template"></a><br>
      <b><a href="ieee/README.md">IEEE</a></b><br>Two columns
    </td>
    <td align="center" width="33%">
      <a href="acm/README.md"><img src="img/acm.png" width="240" alt="A page made with the ACM template"></a><br>
      <b><a href="acm/README.md">ACM</a></b><br>Two columns
    </td>
    <td align="center" width="33%">
      <a href="lncs/README.md"><img src="img/lncs.png" width="240" alt="A page made with the Springer LNCS template"></a><br>
      <b><a href="lncs/README.md">Springer LNCS</a></b><br>One column
    </td>
  </tr>
</table>

### Journals

<table>
  <tr>
    <td align="center" width="33%">
      <a href="elsevier/README.md"><img src="img/elsevier.png" width="240" alt="A page made with the Elsevier template"></a><br>
      <b><a href="elsevier/README.md">Elsevier</a></b><br>One or two columns
    </td>
    <td align="center" width="33%">
      <a href="oup/README.md"><img src="img/oup.png" width="240" alt="A page made with the Oxford University Press template"></a><br>
      <b><a href="oup/README.md">Oxford University Press</a></b><br>Two columns
    </td>
    <td align="center" width="33%">
      <a href="elife/README.md"><img src="img/elife.png" width="240" alt="A page made with the eLife template"></a><br>
      <b><a href="elife/README.md">eLife</a></b><br>One column
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="plos/README.md"><img src="img/plos.png" width="240" alt="A page made with the PLOS template"></a><br>
      <b><a href="plos/README.md">PLOS</a></b><br>One column
    </td>
    <td align="center" width="33%">
      <a href="acs/README.md"><img src="img/acs.png" width="240" alt="A page made with the American Chemical Society template"></a><br>
      <b><a href="acs/README.md">American Chemical Society</a></b><br>One or two columns
    </td>
    <td align="center" width="33%">
      <a href="apa/README.md"><img src="img/apa.png" width="240" alt="A page made with the APA 7th edition template"></a><br>
      <b><a href="apa/README.md">APA 7th edition</a></b><br>One or two columns
    </td>
  </tr>
</table>

### Preprints and theses

<table>
  <tr>
    <td align="center" width="33%">
      <a href="biorxiv/README.md"><img src="img/biorxiv.png" width="240" alt="A page made with the bioRxiv template"></a><br>
      <b><a href="biorxiv/README.md">bioRxiv</a></b><br>Two columns
    </td>
    <td align="center" width="33%">
      <a href="dissertation/README.md"><img src="img/dissertation.png" width="240" alt="A page made with the Dissertation template"></a><br>
      <b><a href="dissertation/README.md">Dissertation</a></b><br>One column
    </td>
  </tr>
</table>

All templates are tested with pandoc 3.7.0.2, TeX Live 2026 and Typst 0.15.1.

## Quick start

You need [pandoc](https://pandoc.org/installing.html), and [Typst](https://github.com/typst/typst#installation) or LaTeX.

### 1. Install the templates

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

### 2. Describe your paper

Put this at the top of your note:

```yaml
---
title: The Butterfly in Three Equations
abstract: Three short equations are enough for weather that nobody can predict.
authors:
  - name: Your Name
    affiliation: Department of Mathematics
    institution: Your University
    email: you@example.com
bibliography: library.bib
---
```

### 3. Export

With Typst:

```bash
pandoc note.md --template=icml.typ --pdf-engine=typst --citeproc --number-sections -o note.pdf
```

With LaTeX:

```bash
pandoc note.md --template=icml.tex --citeproc --number-sections -o note.pdf
```

For another venue, change `icml` to the name of its folder, for example `neurips` or `ieee`.

<details>
<summary>Two limits of pandoc 3.7 with Typst</summary>

- It does not use `--resource-path` for images. If your images are in another folder, also add `--extract-media=media`.
- It writes some math symbols with names that Typst 0.14 removed. The templates add the common ones back, such as `\cap`, `\otimes` and `\langle`. Some rare ones still stop the export, such as `\circledcirc`.

</details>

## Obsidian

With the plugin [Obsidian Enhancing Export](https://github.com/mokeyish/obsidian-enhancing-export/), you export from Obsidian without the terminal.

If the export dialog has the option `Made with`, the plugin includes these templates in both formats. Choose the format `PDF` and then a template.

Older versions only include older versions of the Dissertation and NeurIPS templates. To use a template from this repository there:

1. In the plugin settings, add a new export that uses the PDF template.
2. Set `Latex Template` to `None`.
3. Set the extra arguments to `--pdf-engine=pdflatex --template=icml.tex`, with the name of your template.

For citations, also add `--citeproc --bibliography="/path/to/your/library.bib"`.

For a complete setup with Zotero, citations and figure references, follow the [Obsidian Tutorial for Academic Writing](https://betterhumans.pub/obsidian-tutorial-for-academic-writing-87b038060522).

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

Yes, please open a pull request so we can keep track of the plugins and add you to this page.