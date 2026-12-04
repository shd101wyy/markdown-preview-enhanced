# Save as Markdown

**Markdown Preview Enhanced** supports compilation into **GitHub Flavored Markdown** so that the exported markdown file will include all graphs (as png images), code chunks (hide and only include results), math typesettings (show as image) etc and can be published on GitHub.

## Usage

Right click at the preview, then choose `Save as Markdown`.

The [code chunks](code-chunk.md) are not run again by the export: run them in the preview before, and their last output is written into the file.

## Configurations

You can configure the image directory and output path by front-matter

```yaml
---
markdown:
  image_dir: /assets
  path: output.md
  ignore_from_front_matter: true
  absolute_image_path: false
---

```

**image_dir** `optional`  
Specifies where you want to save generated images. For example, `/assets` means all images will be saved into `assets` directory under project folder. If **image_dir** is not provided, the `imageFolderPath` setting will be used. Default is `/assets`.

**path** `optional`  
Specifies where you want to output your markdown file. If **path** is not specified, `filename_.md` will be used as destination.

**ignore_from_front_matter** `optional`  
If set to `false`, then the `markdown` field will be included in the front-matter.

**absolute_image_path** `optional`  
Determines whether to use absolute or relative image path.

The math expressions become images from the service of the setting `mathRenderingOnlineService`.

## Diagrams

The diagrams that a script draws in the preview are saved as PNG images: `mermaid`, `pele`, `wavedrom`, `puml` and `plantuml`, `viz` and `dot`, `vega`, `vega-lite`. `d2`, `tikz`, `bitfield`, `wsd` and Kroki diagrams stay as code blocks. See [Diagrams](diagrams.md).

## Export on save

Add the front-matter like below:

```yaml
---
export_on_save:
  markdown: true
---

```

So the markdown file will be generated every time you save your markdown source file.

## Known issues

- Math typesettings display might be incorrect.

[➔ Crossnote Server and Standalone Wiki](serve-and-wiki.md)
