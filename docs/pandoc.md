# Pandoc

**Markdown Preview Enhanced** supports `pandoc document export` feature that works similarly to `RStudio Markdown`.  
To use this feature, you need to have [pandoc](https://pandoc.org/) installed.  
Installation instruction of pandoc can be found [here](https://pandoc.org/installing.html).  
You can use `pandoc document export` by right clicking at the preview, then you will see it on the context menu.

---

## Pandoc Parser

By default **Markdown Preview Enhanced** uses [markdown-it](https://github.com/markdown-it/markdown-it) to parse markdown.  
You can also set it to `pandoc` parser from the setting `markdownParser`. The `pandoc` parser is not available in VS Code for the Web.

![Screen Shot 2017-03-07 at 10:05.25 PM](https://i.imgur.com/NdCJBgR.png)

You can also set pandoc arguments for individual files by writing front-matter

```markdown
---
pandoc_args: ["--toc", "--toc-depth=2"]
---
```

The `pandoc_args` of a note are used only when the setting `enableScriptExecution` is on, as they let the note choose the programs pandoc runs. The setting `pandocArguments` is always used.

Please note that `--citeproc` will be automatically added if there is `references` or `bibliography` in your front-matter.

**Attention**: This feature is still experimental. Feel free to post issues or suggestions.  
**Known Issues & Limitations**:

1. `ebook` export has problem.
2. `Code Chunk` is sometimes buggy.

## Front-Matter

`pandoc document export` requires writing `front-matter`.  
More information and tutorial about how to write `front-matter` can be found [here](https://jekyllrb.com/docs/frontmatter/).

## Export

You don't have to use the `Pandoc Parser` that I mentioned above to export files.

The following formats are currently supported, **more formats will be supported in the future.**  
(Some examples are referred from [RStudio Markdown](https://rmarkdown.rstudio.com/formats.html))  
Click the link below to see the document format that you want to export.

- [PDF](pandoc-pdf.md)
- [Word](pandoc-word.md)
- [RTF](pandoc-rtf.md)
- [Beamer](pandoc-beamer.md)

You can also define your own custom document:

- [custom](pandoc-custom.md)

## Export on save

Add the front-matter like below:

```yaml
---
export_on_save:
  pandoc: true
---

```

So pandoc will run every time you save your markdown source file. This takes the setting `enableScriptExecution`: without it, a save does not start the pandoc export.

## Articles

- [Bibliographies and Citations](pandoc-bibliographies-and-citations.md)

## Attention

The diagrams that a script draws in the preview — `mermaid`, `pele`, `wavedrom`, `Vega` and `Vega-lite` — are exported as PNG images, like `PlantUML` and `GraphViz`. `d2`, `tikz` and the others stay as code blocks. See [Diagrams](diagrams.md).  
[code chunk](code-chunk.md) is partially compatible with `pandoc document export`: the chunks are not run again by the export, their last output in the preview is written into the file.  
The `<!-- slide -->` markers of a [presentation](presentation.md) are left out.
