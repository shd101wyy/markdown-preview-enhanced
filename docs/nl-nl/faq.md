# Veelgestelde vragen

1. **Ik kan deze extensie niet vinden?**  
   Zoek op de volledige naam: `markdown-preview-enhanced`.

2. **Ik heb een html-bestand geëxporteerd en wil het implementeren op mijn eigen externe server. Maar wiskundige opmaak (MathJax of KaTeX) werkt niet, wat moet ik doen?**  
   Exporteer met `HTML (offline)`: het stopt de scripts en de stijlen in het bestand. MathJax wordt ook dan van een CDN geladen, dus de lezer moet er online voor zijn. Met KaTeX zit alles wat de wiskunde nodig heeft in het bestand.

3. **Ik heb een presentatie-html-bestand geëxporteerd en wil het op mijn Github Page plaatsen of op afstand implementeren?**  
   Raadpleeg de vorige vraag.

4. **Hoe krijg ik een voorbeeldweergave in een donkere stijl?**  
   Klik met de rechtermuisknop op de voorbeeldweergave en kies `Preview Theme` en een donker thema. Of wijzig de instelling `previewTheme`.  
   De instelling `previewColorScheme` wisselt tussen het lichte en het donkere thema van de voorbeeldweergave, mee met het kleurenthema van VS Code of van het systeem.  
   U kunt ook de opdracht `Markdown Preview Enhanced: Customize CSS (Global)` uitvoeren en vervolgens het bestand `style.less` aanpassen. Zie [CSS aanpassen](customize-css.md).

5. **De voorbeeldweergave is heel erg traag?**  
   Dit kan gebeuren wanneer uw markdown-bestand te groot is, of wanneer u veel wiskunde of grafieken schrijft.  
   Daarom raad ik u aan de functionaliteit `Live Update` uit te schakelen.  
   U kunt `Markdown Preview Enhanced: Toggle Live Update` uitvoeren om het uit te schakelen. Of verhoog de instelling `liveUpdateDebounceMs`.

6. **Sneltoets werkt niet?**  
   Voer `Preferences: Open Keyboard Shortcuts` uit en zoek naar de opdracht, om te zien of een andere opdracht dezelfde toetsen gebruikt. Als u de oorzaak niet vindt, plaats dan een issue op GitHub.

7. **Een Code Chunk wordt niet uitgevoerd?**  
   Code Chunks worden alleen uitgevoerd wanneer de instelling `enableScriptExecution` aan staat. Zie [Code Chunk](code-chunk.md).

8. **Een PlantUML-diagram wordt niet getekend?**  
   Bij de extensie komt geen `plantuml.jar`. Stel `plantumlJarPath` of `plantumlServer` in. Zie [Diagrammen](diagrams.md).

9. **Een export wordt niet aangeboden in VS Code for the Web?**  
   De webextensie kan geen programma's uitvoeren, dus daar zijn geen exports. Zie [Installatie op VS Code](vscode-installation.md).
