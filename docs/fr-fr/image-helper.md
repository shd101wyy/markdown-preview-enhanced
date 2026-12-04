# Aide aux images

L'aide aux images vous aide à copier et téléverser rapidement vos images.

## Utilisation

Pour ouvrir l'aide aux images, vous pouvez exécuter la commande `Markdown Preview Enhanced: Image Helper`, ou cliquer avec le bouton droit sur l'aperçu, puis choisir l'option `Image Helper`. L'aide aux images s'ouvre à l'intérieur de l'aperçu, donc un fichier Markdown doit être ouvert et son aperçu affiché.

![Screen Shot 2017-08-06 at 10.06.48 PM](https://i.loli.net/2017/08/07/5987d95bae68b.png)

- **Link** : saisissez l'adresse d'une image, puis appuyez sur <kbd>enter</kbd>. Un lien vers l'image est inséré dans l'éditeur.
- **Copy image to … folder** : déposez des fichiers image sur la boîte, ou cliquez dessus pour choisir des fichiers. Chaque fichier est copié vers le dossier du paramètre `imageFolderPath` — `assets` à la racine de l'espace de travail par défaut — et un lien vers lui est inséré.
- **Upload** : déposez des fichiers image sur la boîte, ou cliquez dessus pour choisir des fichiers. Chaque fichier est téléversé, et un lien vers lui est inséré. La liste déroulante choisit le service, qui est le paramètre `imageUploader` : `imgur`, `sm.ms` ou `qiniu`. Qiniu a besoin des paramètres `qiniuAccessKey`, `qiniuSecretKey`, `qiniuBucket` et `qiniuDomain`.

La commande `Markdown Preview Enhanced: Show Uploaded Images` ouvre le fichier `image_history.md` du [dossier de configuration global](config.md).

> Coller une image dans l'éditeur, ou déposer un fichier image sur l'éditeur, n'est pas pris en charge dans VS Code. Utilisez pour cela l'aide aux images.

Les paramètres sont décrits dans [Paramètres](settings.md).

[➔ Traduction par IA](ai-translation.md)
