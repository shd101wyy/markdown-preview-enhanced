# Documentation développeur

N'hésitez pas à soumettre des pull requests, signaler des problèmes, ou demander de nouvelles fonctionnalités !

## Développer ce paquet pour VS Code

- L'extension est [vscode-markdown-preview-enhanced](https://github.com/shd101wyy/vscode-markdown-preview-enhanced). Clonez-la, exécutez `pnpm install`, ouvrez le dossier dans **vscode** et commencez le débogage.
- Le rendu du Markdown — l'aperçu lui-même, les diagrammes, les mathématiques, les exportations — est fait par son moteur [crossnote](https://github.com/shd101wyy/crossnote). Un changement de ce que montre l'aperçu est un changement dans ce dépôt ; l'extension le charge comme dépendance.

Les deux dépôts décrivent comment les construire et les tester dans leur `AGENTS.md`.

## La documentation

Ces pages se trouvent dans [markdown-preview-enhanced](https://github.com/shd101wyy/markdown-preview-enhanced) et sont affichées par [docsify](https://docsify.js.org/). La page anglaise est `docs/<name>.md` ; une traduction est `docs/<language>/<name>.md`. Une page qui n'a pas encore de traduction s'ouvre en anglais.

[➔ Extra](extra.md)
