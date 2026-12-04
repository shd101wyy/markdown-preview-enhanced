# FAQ

1. **Je ne trouve pas cette extension ?**  
   Veuillez rechercher son nom complet : `markdown-preview-enhanced`.

2. **J'ai exporté un fichier html et je souhaite le déployer sur mon propre serveur distant. Mais la composition mathématique (MathJax ou KaTeX) ne fonctionne pas, que dois-je faire ?**  
   Exportez avec `HTML (offline)` : il place les scripts et les styles dans le fichier. MathJax est chargé depuis un CDN même dans ce cas, le lecteur doit donc être en ligne pour cela. Avec KaTeX, tout ce dont les mathématiques ont besoin se trouve dans le fichier.

3. **J'ai exporté un fichier html de présentation et je souhaite le mettre sur ma page GitHub ou le déployer à distance ?**  
   Veuillez consulter la dernière question.

4. **Comment obtenir un aperçu en style sombre ?**  
   Cliquez avec le bouton droit sur l'aperçu, puis choisissez `Preview Theme` et un thème sombre. Ou modifiez le paramètre `previewTheme`.  
   Le paramètre `previewColorScheme` bascule entre le thème clair et le thème sombre de l'aperçu selon le thème de couleurs de VS Code ou du système.  
   Vous pouvez aussi exécuter la commande `Markdown Preview Enhanced: Customize CSS (Global)`, puis modifier le fichier `style.less`. Voir [Personnaliser le CSS](customize-css.md).

5. **L'aperçu est très très lent ?**  
   Cela peut se produire lorsque votre fichier Markdown est trop grand, ou que vous écrivez trop de formules mathématiques ou de graphiques.  
   Je vous recommande donc de désactiver la fonctionnalité `Live Update`.  
   Vous pouvez exécuter `Markdown Preview Enhanced: Toggle Live Update` pour la désactiver. Ou augmentez le paramètre `liveUpdateDebounceMs`.

6. **Les raccourcis clavier ne fonctionnent pas ?**  
   Exécutez `Preferences: Open Keyboard Shortcuts` et recherchez la commande, pour voir si une autre commande prend les mêmes touches. Si vous ne trouvez pas la cause, postez un problème sur GitHub.

7. **Un Code Chunk ne s'exécute pas ?**  
   Les Code Chunks ne s'exécutent que lorsque le paramètre `enableScriptExecution` est activé. Voir [Code Chunk](code-chunk.md).

8. **Un diagramme PlantUML n'est pas dessiné ?**  
   Aucun `plantuml.jar` n'est fourni avec l'extension. Définissez `plantumlJarPath` ou `plantumlServer`. Voir [Diagrammes](diagrams.md).

9. **Une exportation n'est pas proposée dans VS Code pour le Web ?**  
   L'extension web ne peut pas exécuter de programmes, il n'y a donc pas d'exportations dans ce cas. Voir [Installation sur VS Code](vscode-installation.md).
