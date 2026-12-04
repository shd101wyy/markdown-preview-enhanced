# 目录列表（TOC）

**Markdown Preview Enhanced** 可以为你的 markdown 文件创建 `TOC`。
你可以按下 <kbd>cmd-shift-p</kbd>，然后选择 `Markdown Preview Enhanced: Create TOC` 来创建 `TOC`。
可以创建多个 TOC。
如果你想从 `TOC` 中排除某个标题，请在该标题**之后**追加 `{ignore=true}`。

![screen shot 2018-03-14 at 12 03 00 pm](https://user-images.githubusercontent.com/1908863/37418218-bb624e62-277f-11e8-88f5-8747a1c2e012.png)

> TOC 将会在你的 markdown 文件保存时更新。
> 你需要保持预览打开才能更新 TOC。

该命令会在光标处插入如下所示的一行；它的选项就是下一节中的那些选项：

```markdown
<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->
```

## 设置

- **orderedList**
  是否使用有序列表。
- **depthFrom**, **depthTo**
  `[1~6]`，包含边界。
- **ignoreLink**
  如果设置为 `true`，那么 TOC 条目将不会是超链接。
- **tab**
  `TOC` 的每一级的缩进。

## [TOC]

你也可以通过在你的 markdown 文件中输入 `[TOC]` 来创建 `TOC`。
例如：

```markdown
[TOC]

# 标题 1

## 标题 2 {ignore=true}

标题 2 将会被目录忽略。
```

但是，**这种方式只会在预览中显示 TOC**，编辑器中的内容保持不变。

## [TOC] 以及边栏 TOC 的设置

你可以通过编写 front-matter 来设置 `[TOC]` 以及边栏 TOC：

```markdown
---
toc:
  depth_from: 1
  depth_to: 6
  ordered: false
---
```

[➔ 导入文件](zh-cn/file-imports.md)
