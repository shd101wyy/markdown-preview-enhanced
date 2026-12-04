# Backlinks and Graph View

Both features work on the links between the notes of a workspace: [wikilinks](markdown-basics.md?id=wikilinks) such as `[[Note]]`, links to another Markdown file, and embeds. A note that links to the note you are reading is a _backlink_ of it.

## Backlinks

The backlinks of a note are shown at the end of its preview:

- Click the chain-link button `Toggle backlinks` in the bar at the bottom of the preview.
- Or set `alwaysShowBacklinksInPreview` to show them in every preview. The pin button at the top of the backlinks turns this setting on or off.
- The refresh button of the backlinks computes them again.

For every note that links to the current one, the title of that note is shown as a link, with the text of each place that links and a button that opens the note at that line. The notes are ordered by the time of their last change, the newest first. Backlinks are not shown in a [presentation](presentation.md).

## Graph View

Run `Markdown Preview Enhanced: Open Graph View`, or choose `Open Graph View` in the context menu of the preview or of the editor, or click the button in the bar at the bottom of the preview. The graph opens in a panel beside the editor.

Every note of the workspace is a node, and every link between two notes is a line. The more links a note has, the larger its node. The node of the active file is marked, and the graph is built again when a Markdown file is saved.

- **Search notes**: find a note by its name.
- **Global**: the whole workspace. **Local**: only the notes that are connected to the current file. The slider sets how many links away a note may be, from 1 to 5.
- The direction of the links: all of them, only the links of the current file, the links from the current file to others, or the links from other files to the current one.
- **Color nodes by folder**.
- Drag the canvas to move it, and turn the mouse wheel to zoom in and out. Hover a node to highlight its links; click a node to open the note — a note that does not exist yet is created.

[➔ Math](math.md)
