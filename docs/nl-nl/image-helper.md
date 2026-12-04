# Afbeeldingshulp

De afbeeldingshulp helpt u uw afbeeldingen snel te kopiëren en te uploaden.

## Toepassingen

Om de afbeeldingshulp te openen, kunt u de opdracht `Markdown Preview Enhanced: Image Helper` uitvoeren, of met de rechtermuisknop op de voorbeeldweergave klikken en vervolgens de optie `Image Helper` kiezen. De hulp opent binnen de voorbeeldweergave, dus er moet een Markdown-bestand open zijn waarvan de voorbeeldweergave wordt getoond.

![Screen Shot 2017-08-06 at 10.06.48 PM](https://i.loli.net/2017/08/07/5987d95bae68b.png)

- **Link**: voer het adres van een afbeelding in en druk op <kbd>enter</kbd>. Er wordt een koppeling naar de afbeelding in de editor ingevoegd.
- **Copy image to … folder**: sleep afbeeldingsbestanden op het vak, of klik erop om bestanden te kiezen. Elk bestand wordt gekopieerd naar de map van de instelling `imageFolderPath` — standaard `assets` in de root van de werkruimte — en er wordt een koppeling ernaartoe ingevoegd.
- **Upload**: sleep afbeeldingsbestanden op het vak, of klik erop om bestanden te kiezen. Elk bestand wordt geüpload en er wordt een koppeling ernaartoe ingevoegd. De keuzelijst kiest de dienst, dat is de instelling `imageUploader`: `imgur`, `sm.ms` of `qiniu`. Qiniu heeft de instellingen `qiniuAccessKey`, `qiniuSecretKey`, `qiniuBucket` en `qiniuDomain` nodig.

De opdracht `Markdown Preview Enhanced: Show Uploaded Images` opent het bestand `image_history.md` van de [globale configuratiemap](config.md).

> Een afbeelding in de editor plakken, of een afbeeldingsbestand op de editor slepen, wordt niet ondersteund in VS Code. Gebruik hiervoor de afbeeldingshulp.

De instellingen worden beschreven bij [Instellingen](settings.md).

[➔ AI-vertaling](ai-translation.md)
