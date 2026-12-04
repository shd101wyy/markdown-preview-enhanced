# Preguntas frecuentes

1. **¿No encuentro la extensión?**  
   Por favor busca su nombre completo: `markdown-preview-enhanced`.

2. **Exporté un archivo HTML y quiero desplegarlo en mi propio servidor remoto. Pero la composición matemática (MathJax o KaTeX) no funciona, ¿qué debo hacer?**  
   Exporta con `HTML (offline)`: mete los scripts y los estilos en el archivo. Aun así MathJax se carga de un CDN, así que el lector tiene que estar en línea para él. Con KaTeX todo lo que necesitan las matemáticas está en el archivo.

3. **Exporté un archivo HTML de presentación y quiero ponerlo en mi GitHub Page o desplegarlo de forma remota.**  
   Por favor consulta la pregunta anterior.

4. **¿Cómo obtengo una vista previa de estilo oscuro?**  
   Haz clic derecho en la vista previa y elige `Preview Theme` y un tema oscuro. O cambia el ajuste `previewTheme`.  
   El ajuste `previewColorScheme` alterna entre el tema claro y el oscuro de la vista previa siguiendo el tema de color de VS Code o del sistema.  
   También puedes ejecutar el comando `Markdown Preview Enhanced: Customize CSS (Global)` y modificar el archivo `style.less`. Consulta [Personalizar CSS](customize-css.md).

5. **La vista previa va lentísima.**  
   Esto puede ocurrir cuando tu archivo Markdown es muy grande, o estás escribiendo muchas expresiones matemáticas o gráficos.  
   Por eso te recomendaría desactivar la funcionalidad `Live Update`.  
   Puedes ejecutar `Markdown Preview Enhanced: Toggle Live Update` para desactivarla. O subir el ajuste `liveUpdateDebounceMs`.

6. **¿Los atajos de teclado no funcionan?**  
   Ejecuta `Preferences: Open Keyboard Shortcuts` y busca el comando, para ver si otro comando ocupa las mismas teclas. Si no encuentras la causa, publica un issue en GitHub.

7. **Un Code Chunk no se ejecuta.**  
   Los Code Chunks solo se ejecutan cuando el ajuste `enableScriptExecution` está activado. Consulta [Code Chunk](code-chunk.md).

8. **Un diagrama PlantUML no se dibuja.**  
   La extensión no trae ningún `plantuml.jar`. Establece `plantumlJarPath` o `plantumlServer`. Consulta [Diagramas](diagrams.md).

9. **¿No se ofrece una exportación en VS Code para la Web?**  
   La extensión web no puede ejecutar programas, así que ahí no hay exportaciones. Consulta [Instalación en VS Code](vscode-installation.md).
