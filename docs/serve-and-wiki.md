# Crossnote Server and Standalone Wiki

Both features work on the Markdown files of the folders of the workspace. Neither is available in VS Code for the Web.

## Crossnote Server

Run `Markdown Preview Enhanced: Start Crossnote Server` to browse and edit the notes of the workspace in a browser tab. VS Code shows the message `crossnote server is running at http://127.0.0.1:3000` with the button `Open in browser`.

The page is the same preview as the one of the extension, with the [configuration](config.md) of the workspace, in an editor of its own:

- Pick a file with <kbd>ctrl-p</kbd> (or <kbd>cmd-p</kbd> on macOS), open it in tabs, split the page into panes, and switch to the zen mode.
- The preview follows the file: it is rendered again when the file changes on the disk, whichever program changed it.
- Edit the note in the editor inside the preview; the file is written at once. A click on the box of a task list writes the file too.
- [Code chunks](code-chunk.md) can be run, the [exports](html.md) of the context menu work, and there is a [graph view](backlinks-and-graph.md) of the whole workspace.

The server listens on `127.0.0.1` only, so it cannot be reached from another computer, and it asks for no password. The port comes from the setting `crossnoteServePort` (`3000` by default). When the default port is taken, the next free one is used; a port you chose yourself has to be free.

Run `Markdown Preview Enhanced: Stop Crossnote Server` to stop it. It also stops when VS Code is closed.

## Standalone Wiki

Run `Markdown Preview Enhanced: Build standalone Wiki (HTML)`, or choose `Export` → `Wiki` in the context menu of the preview, to pack the notes of the workspace into **one HTML file**. The file opens in any browser: no server, no extension.

- It holds every Markdown file of the folders of the workspace (`.md`, `.markdown`, `.mdx`), each rendered in advance. `node_modules`, `.git` and the folders that start with a dot are left out, as is what `.gitignore` excludes.
- It opens with the same editor as the crossnote server: tabs, split panes, the file picker of <kbd>ctrl-p</kbd> (<kbd>cmd-p</kbd>), the zen mode.
- Links between notes, [wikilinks](markdown-basics.md?id=wikilinks), diagrams, math, the table of contents at the side, the zoom, the graph view and the backlinks work. The themes of the preview, of the code blocks and of the presentations can be switched in the context menu.
- Local images are embedded in the file. Images from the web are downloaded once and embedded too (up to 8 MB each); one that cannot be fetched keeps its address.
- The wiki is read-only: notes cannot be edited, code chunks cannot be run, and there is no export.

A note that cannot be rendered is left out. For a large collection of notes the file grows large, as every note and every image is in it. Math that MathJax draws is loaded from a CDN, so the reader has to be online; KaTeX is part of the file.

[➔ Configuration](config.md)
