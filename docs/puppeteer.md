# Chrome (Puppeteer) export

## Installation

You need to have the [Chrome browser](https://www.google.com/chrome/) installed.

> There is an extension setting with name `chromePath` that allows you to specify the path to the chrome executable. By default you don't have to modify it. The MPE extension will look for the path automatically.

The export is not available in VS Code for the Web.

## Usage

Right click at the preview, then choose `Chrome (Puppeteer)`. Then choose `PDF`, `PNG` or `JPEG`. The file `<name>.pdf`, `<name>.png` or `<name>.jpeg` is written next to the Markdown file.

A presentation is printed with one page per slide. See [Presentation](presentation.md).

## Configure puppeteer

You could write [PDF](https://pptr.dev/api/puppeteer.pdfoptions) and [Screenshot](https://pptr.dev/api/puppeteer.screenshotoptions) export configuration inside front-matter. For example:

```yaml
---
puppeteer:
  landscape: true
  format: "A4"
  timeout: 3000 # <= Special config, which means waitFor 3000 ms
---

```

By default a PDF has a margin of `1cm` on every side, and the whole page is written to a PNG or a JPEG file.

The settings `chromePath`, `puppeteerArgs` and `puppeteerWaitForTimeout` are described at [Settings](settings.md). A PDF prints its background only when `printBackground` is on.

## Export on save

```yaml
---
export_on_save:
  puppeteer: true # exports a PDF on save
  # puppeteer: "png" # exports a PNG file on save
  # puppeteer: ["pdf", "png"] # exports both on save
---

```

## Customize CSS

<kbd>cmd-shift-p</kbd> then run `Markdown Preview Enhanced: Customize CSS (Global)` command to open `style.less` file, then add and modify the following lines:

```less
.markdown-preview.markdown-preview {
  @media print {
    // your code here
  }
}
```
