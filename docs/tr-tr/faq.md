# SSS

1. **Bu uzantıyı bulamıyorum?**  
   Lütfen tam adını arayın: `markdown-preview-enhanced`.

2. **Bir HTML dosyası dışa aktardım ve kendi uzak sunucumda dağıtmak istiyorum. Ancak matematik dizgisi (MathJax veya KaTeX) çalışmıyor, ne yapmalıyım?**  
   `HTML (offline)` ile dışa aktarın: betikleri ve stilleri dosyanın içine koyar. O zaman bile MathJax bir CDN'den yüklenir, bu yüzden okuyucunun bunun için çevrimiçi olması gerekir. KaTeX ile matematiğin ihtiyaç duyduğu her şey dosyanın içindedir.

3. **Bir sunum HTML dosyası dışa aktardım ve GitHub Pages'te yayımlamak veya uzaktan dağıtmak istiyorum?**  
   Lütfen son soruya bakın.

4. **Koyu stil önizlemeyi nasıl alabilirim?**  
   Önizlemeye sağ tıklayın, ardından `Preview Theme`'i ve koyu bir temayı seçin. Ya da `previewTheme` ayarını değiştirin.  
   `previewColorScheme` ayarı, önizlemenin açık ve koyu temasını VS Code'un ya da sistemin renk temasına göre değiştirir.  
   Ayrıca `Markdown Preview Enhanced: Customize CSS (Global)` komutunu çalıştırıp `style.less` dosyasını değiştirebilirsiniz. [CSS Özelleştirme](customize-css.md) sayfasına bakın.

5. **Önizleme çok çok yavaş?**  
   Bu, markdown dosyanız çok büyük olduğunda veya çok fazla matematik ya da grafik yazdığınızda olabilir.  
   Bu nedenle `Live Update` özelliğini devre dışı bırakmanızı öneririm.  
   Devre dışı bırakmak için `Markdown Preview Enhanced: Toggle Live Update` komutunu çalıştırabilirsiniz. Ya da `liveUpdateDebounceMs` ayarını yükseltebilirsiniz.

6. **Klavye kısayolu çalışmıyor?**  
   Aynı tuşları başka bir komutun alıp almadığını görmek için `Preferences: Open Keyboard Shortcuts` komutunu çalıştırın ve komutu arayın. Nedenini bulamıyorsanız GitHub'da bir sorun bildirin.

7. **Bir code chunk çalışmıyor?**  
   Code chunk'lar yalnızca `enableScriptExecution` ayarı açıkken çalışır. [Code Chunk](code-chunk.md) sayfasına bakın.

8. **Bir PlantUML diyagramı çizilmiyor?**  
   Uzantıyla birlikte bir `plantuml.jar` gelmez. `plantumlJarPath` veya `plantumlServer` değerini ayarlayın. [Diyagramlar](diagrams.md) sayfasına bakın.

9. **VS Code for the Web'de bir dışa aktarma sunulmuyor?**  
   Web uzantısı program çalıştıramaz, bu yüzden orada dışa aktarma yoktur. [VS Code'a Kurulum](vscode-installation.md) sayfasına bakın.
