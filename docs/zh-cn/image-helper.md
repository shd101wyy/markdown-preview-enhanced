# 图片助手

图片助手帮助你快速地拷贝和上传图片。

## 使用

要打开图片助手，可以运行 `Markdown Preview Enhanced: Image Helper` 命令，或者右键点击预览，然后选择 `Image Helper` 选项。图片助手在预览之内打开，所以必须有一个 Markdown 文件被打开并且显示了它的预览。

![Screen Shot 2017-08-06 at 10.06.48 PM](https://i.loli.net/2017/08/07/5987d95bae68b.png)

- **Link**：输入一个图片的地址，然后按 <kbd>enter</kbd>。指向这个图片的链接会被插入到编辑器中。
- **Copy image to … folder**：把图片文件拖放到方框上，或者点击它来选择文件。每个文件都会被拷贝到设置 `imageFolderPath` 指定的文件夹——默认为工作区根目录中的 `assets`——并把指向它的链接插入进来。
- **Upload**：把图片文件拖放到方框上，或者点击它来选择文件。每个文件都会被上传，并把指向它的链接插入进来。下拉框用来选择服务，也就是设置 `imageUploader`：`imgur`、`sm.ms` 或 `qiniu`。七牛云需要设置 `qiniuAccessKey`、`qiniuSecretKey`、`qiniuBucket` 和 `qiniuDomain`。

命令 `Markdown Preview Enhanced: Show Uploaded Images` 会打开[全局配置文件夹](zh-cn/config.md)中的 `image_history.md` 文件。

> VS Code 不支持把图片粘贴到编辑器中，也不支持把图片文件拖放到编辑器上。请改用图片助手。

这些设置记录在[设置](zh-cn/settings.md)中。

[➔ AI 翻译](zh-cn/ai-translation.md)
