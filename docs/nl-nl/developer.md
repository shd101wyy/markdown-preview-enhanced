# Ontwikkelaar

Stel gerust pull requests in, meld problemen of vraag nieuwe functies aan!

## Dit pakket ontwikkelen voor VS Code

- De extensie is [vscode-markdown-preview-enhanced](https://github.com/shd101wyy/vscode-markdown-preview-enhanced). Kloon die, voer `pnpm install` uit, open de map in **vscode** en begin met debuggen.
- Het renderen van de Markdown — de voorbeeldweergave zelf, de diagrammen, de wiskunde, de exports — wordt gedaan door zijn engine [crossnote](https://github.com/shd101wyy/crossnote). Een wijziging van wat de voorbeeldweergave toont is een wijziging daar; de extensie laadt het als dependency.

Beide repositories beschrijven in hun `AGENTS.md` hoe ze worden gebouwd en getest.

## De documentatie

Deze pagina's staan in [markdown-preview-enhanced](https://github.com/shd101wyy/markdown-preview-enhanced) en worden getoond door [docsify](https://docsify.js.org/). De Engelse pagina is `docs/<name>.md`; een vertaling is `docs/<language>/<name>.md`. Een pagina die nog geen vertaling heeft, opent in het Engels.

[➔ Extra](extra.md)
