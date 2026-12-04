# Perguntas Frequentes (FAQ)

1. **Não consigo encontrar esta extensão?**  
   Por favor, pesquise pelo nome completo dela: `markdown-preview-enhanced`.

2. **Exportei um arquivo HTML e quero implantá-lo no meu servidor remoto. Mas a composição matemática (MathJax ou KaTeX) não funciona. O que devo fazer?**  
   Exporte com `HTML (offline)`: ele põe os scripts e os estilos dentro do arquivo. Mesmo assim, o MathJax é carregado de uma CDN, então o leitor precisa estar online para ele. Com o KaTeX, tudo o que a matemática precisa está no arquivo.

3. **Exportei um arquivo HTML de apresentação e quero colocá-lo no meu GitHub Page ou implantá-lo remotamente?**  
   Por favor, consulte a pergunta anterior.

4. **Como obtenho uma visualização em estilo escuro?**  
   Clique com o botão direito na visualização e escolha `Preview Theme` e um tema escuro. Ou altere a configuração `previewTheme`.  
   A configuração `previewColorScheme` alterna entre o tema claro e o tema escuro da visualização conforme o tema de cores do VS Code ou do sistema.  
   Você também pode executar o comando `Markdown Preview Enhanced: Customize CSS (Global)` e depois modificar o arquivo `style.less`. Veja [Personalizar CSS](customize-css.md).

5. **A visualização está extremamente lenta?**  
   Isso pode acontecer quando seu arquivo Markdown é muito grande, ou você está escrevendo muitas fórmulas matemáticas ou gráficos.  
   Portanto, recomendo desativar a funcionalidade `Live Update`.  
   Você pode executar `Markdown Preview Enhanced: Toggle Live Update` para desativá-la. Ou aumente a configuração `liveUpdateDebounceMs`.

6. **O atalho de teclado não funciona?**  
   Execute `Preferences: Open Keyboard Shortcuts` e pesquise o comando, para ver se outro comando usa as mesmas teclas. Se você não encontrar a causa, publique uma issue no GitHub.

7. **Um code chunk não é executado?**  
   Os code chunks só são executados quando a configuração `enableScriptExecution` está ativada. Veja [Code Chunk](code-chunk.md).

8. **Um diagrama PlantUML não é desenhado?**  
   Nenhum `plantuml.jar` vem com a extensão. Defina `plantumlJarPath` ou `plantumlServer`. Veja [Diagramas](diagrams.md).

9. **Uma exportação não é oferecida no VS Code para a Web?**  
   A extensão web não pode executar programas, então não há exportações lá. Veja [Instalação no VS Code](vscode-installation.md).
