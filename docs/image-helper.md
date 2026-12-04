# Image Helper

The image helper helps you to quickly copy and upload your images.

## Usages

To open image helper, you can run `Markdown Preview Enhanced: Image Helper` command, or right click at the preview, then choose the `Image Helper` option. The helper opens inside the preview, so a Markdown file has to be open and its preview shown.

![Screen Shot 2017-08-06 at 10.06.48 PM](https://i.loli.net/2017/08/07/5987d95bae68b.png)

- **Link**: enter the address of an image, then press <kbd>enter</kbd>. A link to the image is inserted into the editor.
- **Copy image to … folder**: drop image files on the box, or click it to choose files. Each file is copied to the folder of the setting `imageFolderPath` — `assets` in the root of the workspace by default — and a link to it is inserted.
- **Upload**: drop image files on the box, or click it to choose files. Each file is uploaded, and a link to it is inserted. The dropdown box chooses the service, which is the setting `imageUploader`: `imgur`, `sm.ms` or `qiniu`. Qiniu needs the settings `qiniuAccessKey`, `qiniuSecretKey`, `qiniuBucket` and `qiniuDomain`.

The command `Markdown Preview Enhanced: Show Uploaded Images` opens the file `image_history.md` of the [global configuration folder](config.md).

> Pasting an image into the editor, or dropping an image file on the editor, is not supported in VS Code. Use the image helper for it.

The settings are described at [Settings](settings.md).

[➔ AI Translation](ai-translation.md)
