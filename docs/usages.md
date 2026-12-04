# Usages

Open the **Command Palette** (<kbd>ctrl-shift-p</kbd>, or <kbd>cmd-shift-p</kbd> on macOS) and type `Markdown Preview Enhanced` to list the commands of the extension. In a VS Code that is not in English the commands carry the same names translated, and start with `MPE:`.

> This page is about the VS Code extension. The Atom package is [no longer maintained](installation.md).

> The <kbd>cmd</kbd> key for _Windows_ and _Linux_ is <kbd>ctrl</kbd>.

## Commands

### Open a preview

- **Markdown Preview Enhanced: Open Preview**  
  <kbd>ctrl-shift-v</kbd>  
  Open the preview in the current editor group, and focus it.

- **Markdown Preview Enhanced: Open Preview to the Side**  
  <kbd>ctrl-k v</kbd>  
  Open the preview next to the editor, and keep the editor focused.

- **Markdown Preview Enhanced: Open Locked Preview to the Side**  
  <kbd>ctrl-k shift-l</kbd>  
  The same, and lock the preview to this file.

- **Markdown Preview Enhanced: Toggle Preview Lock**  
  <kbd>ctrl-k ctrl-shift-l</kbd>  
  Lock or unlock the preview. A locked preview does not follow you to another file; its tab is titled `[Locked] filename.md`.

- **Markdown Preview Enhanced: Open Preview in Side Panel**  
  Show the preview in the Secondary Side Bar, where it stays while you switch between files. The title bar of the panel has buttons to lock it, to refresh it, to open the source file, and to move the preview into an editor tab. The setting `automaticallyShowPreviewInSidePanel` shows the preview of every Markdown file you open there.

Which preview you get when you open a file is decided by the setting `previewMode`:

- **Single Preview** (the default): one preview tab is shared by all editors. It shows the file of the active editor, so opening another file changes what it shows — unless it is locked.
- **Multiple Previews**: every file has a preview tab of its own.
- **Previews Only**: a Markdown file opens as a preview instead of a text editor. Edit the file in the preview itself: hover the block you want to change and choose the edit button, or right-click the preview and choose `Edit Markdown` → `Open In-preview Editor`.

Restart VS Code after you change the setting.

### Work with notes

- **Markdown Preview Enhanced: Open Graph View**  
  Show the notes of the workspace as a graph. See [Backlinks and Graph View](backlinks-and-graph.md).

- **Markdown Preview Enhanced: Copy Block Reference**  
  Add a `^block-id` to the paragraph at the cursor, if it has none, and copy a link to it. See [Block references](markdown-basics.md?id=block-references-block-id). The command is listed only while `enableWikiLinkSyntax` is on.

- **Markdown Preview Enhanced: Copy Current Source Path**  
  **Markdown Preview Enhanced: Copy Current Source Relative Path**  
  Copy the path of the file shown in the preview.

- **Markdown Preview Enhanced: Open Current Source in Editor**  
  **Markdown Preview Enhanced: Open Current Source in Editor and Close Preview**  
  Open the file shown in the preview in a text editor.

- **Markdown Preview Enhanced: Sync Preview**  
  <kbd>ctrl-shift-s</kbd>  
  Scroll the preview to the line of the cursor in the editor.

### Insert into the editor

- **Markdown Preview Enhanced: Create TOC**  
  Insert a table of contents that is updated when the file is saved. [doc is here](toc.md).

- **Markdown Preview Enhanced: Insert New Slide**  
  Insert `<!-- slide -->` and start the [presentation mode](presentation.md).

- **Markdown Preview Enhanced: Insert Table**  
  Insert a Markdown table.

- **Markdown Preview Enhanced: Insert Page Break**  
  Insert `<!-- pagebreak -->`.

### Customize

Each of these opens a file; every one exists in a global and in a workspace version. See [Configuration](config.md).

- **Markdown Preview Enhanced: Customize CSS (Global)**, **(Workspace)**  
  The style of the preview. Here is a quick [tutorial](customize-css.md).

- **Markdown Preview Enhanced: Open Config Script (Global)**, **(Workspace)**  
  The `config.js` script.

- **Markdown Preview Enhanced: Extend Parser (Global)**, **(Workspace)**  
  The `parser.js` script. [doc is here](extend-parser.md).

- **Markdown Preview Enhanced: Customize Preview Html Head (Global)**, **(Workspace)**  
  The `head.html` file.

### Images

- **Markdown Preview Enhanced: Image Helper**  
  Insert the link of an image, copy an image file into the workspace, or upload one. [doc is here](image-helper.md).
  ![screen shot 2017-06-06 at 3 42 31 pm](https://user-images.githubusercontent.com/1908863/26850896-c43be8e2-4ace-11e7-802d-6a7b51bf3130.png)

- **Markdown Preview Enhanced: Show Uploaded Images**  
  Open the file `image_history.md` of the [global configuration folder](config.md).

### Run code

- **Markdown Preview Enhanced: Run Code Chunk**  
  <kbd>shift-enter</kbd>  
  Run the [Code Chunk](code-chunk.md) the cursor is in.

- **Markdown Preview Enhanced: Run All Code Chunks**  
  <kbd>ctrl-shift-enter</kbd>  
  Run all [Code Chunks](code-chunk.md).

Code chunks run only when the setting `enableScriptExecution` is on.

### Switch a setting

- **Markdown Preview Enhanced: Toggle Scroll Sync**  
  Turn the automatic scroll sync on or off.

- **Markdown Preview Enhanced: Toggle Live Update**  
  Turn the live update on or off. While it is off, the preview is rendered only when the file is saved.

- **Markdown Preview Enhanced: Toggle Break On Single New Line**  
  Turn line breaks on a single newline on or off.

### Translate

- **Markdown Preview Enhanced: Set AI Translation API Key**
- **Markdown Preview Enhanced: Translate Current Preview**
- **Markdown Preview Enhanced: Show Original Translation**  
  Translate the preview into Chinese with an AI provider of your choice. [doc is here](ai-translation.md).

### Serve and export a wiki

- **Markdown Preview Enhanced: Start Crossnote Server**, **Stop Crossnote Server**  
  Browse the notes of the workspace in a browser.

- **Markdown Preview Enhanced: Build standalone Wiki (HTML)**  
  Pack the notes of the workspace into one HTML file. [doc is here](serve-and-wiki.md).

## In the preview

**Right-click** the preview to open its context menu:

![context menu](https://user-images.githubusercontent.com/1908863/28199502-b9ba39c6-682b-11a7-8bb9-89661100389e.png)

- `Copy` (when text is selected), `Open Graph View`, `Open in Browser`, `Translate` / `Show Original`.
- `Export`: `HTML`, `Chrome (Puppeteer)`, `PDF (Prince)`, `eBook`, `Pandoc`, `Save as Markdown` and `Wiki`. See [Document Export](html.md).
- `Edit Markdown`: open the file in the editor, or in the editor inside the preview.
- `Zen Mode`: hide the buttons and the editor inside the preview until the mouse moves over them.
- `Image Helper`, `Sync Source`, `Zoom`.
- `Preview Theme`, `Code Block Theme`, `Reveal.js Theme`: the same themes as the settings, changed for the workspace at once.

Around the preview:

- The buttons at the top right, shown while the mouse is over the preview, scroll back to the top, refresh the preview (its caches are cleared and the file is rendered again), and toggle the table of contents.
- The bar at the bottom shows the reading time and has buttons for the graph view, the [backlinks](backlinks-and-graph.md), the zoom, and the menu.
- <kbd>esc</kbd> toggles the table of contents at the side of the preview. In a presentation it toggles the overview.
- <kbd>ctrl-shift-s</kbd> while the preview is focused scrolls the editor to the text you are reading — the `Sync Source` item of the menu.
- Hold <kbd>ctrl</kbd> (or <kbd>cmd</kbd>) and turn the mouse wheel to zoom the preview. It zooms from 20% to 500%; the menu and the bar at the bottom have buttons for it too. The setting `mouseWheelZoom` turns the wheel off.
- Click an image to show it over the whole window. <kbd>esc</kbd> or a click on the background closes it.
- Hover a block to copy its Markdown, edit it in the preview, or copy it to the clipboard as an image.

The scroll sync is on by default: the preview follows the cursor in the editor, and scrolling the preview scrolls the editor. The settings `scrollSync`, `clickPreviewToRevealSource` and `highlightEditorSelectionInPreview` decide what is synced.

## Keyboard Shortcuts

| Shortcuts                              | Functionality                                               |
| -------------------------------------- | ----------------------------------------------------------- |
| <kbd>ctrl-shift-v</kbd>                | Open preview                                                |
| <kbd>ctrl-k v</kbd>                    | Open preview to the side                                    |
| <kbd>ctrl-k shift-l</kbd>              | Open locked preview to the side                             |
| <kbd>ctrl-k ctrl-shift-l</kbd>         | Toggle preview lock                                         |
| <kbd>ctrl-shift-s</kbd>                | Sync preview (in the editor) / sync source (in the preview) |
| <kbd>shift-enter</kbd>                 | Run code chunk                                              |
| <kbd>ctrl-shift-enter</kbd>            | Run all code chunks                                         |
| <kbd>esc</kbd> (in the preview)        | Toggle the table of contents                                |
| <kbd>ctrl</kbd>/<kbd>cmd</kbd> + wheel | Zoom the preview                                            |

## Package settings

### VS Code

Run `Preferences: Open Settings` and search `@ext:shd101wyy.markdown-preview-enhanced` to see every setting of the extension. In `settings.json` the settings start with `markdown-preview-enhanced.`.

![package settings](https://user-images.githubusercontent.com/1908863/28199551-2719acb8-682c-11e7-8163-e064ad8fe41c.png)

All settings are described at [Settings](settings.md).

### Atom

To open the package settings, press <kbd>cmd-shift-p</kbd> then choose `Settings View: Open`, then click `Packages`.

Search `markdown-preview-enhanced` under `Installed Packages`:  
![screen shot 2017-06-06 at 3 57 22 pm](https://user-images.githubusercontent.com/1908863/26851561-d6b1ca30-4ad0-11e7-96fd-6e436b5de45b.png)

Click `Settings` button:

![screen shot 2017-07-14 at 12 35 13 am](https://user-images.githubusercontent.com/1908863/28199574-50595dbc-682c-11e7-9d94-264e46387da8.png)

[➔ Markdown Basics](markdown-basics.md)
