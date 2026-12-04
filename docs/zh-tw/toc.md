# 目錄列表（TOC）

**Markdown Preview Enhanced** 支援你在 markdown 檔案中創建 `TOC`。
你可以通過 <kbd>cmd-shift-p</kbd> 然後選擇 `Markdown Preview Enhanced: Create TOC` 命令來創建 `TOC`。
可以創建多個 TOC。
如果你想要在你的 `TOC` 中排除一個標題，請在你的標題 **後面** 添加 `{ignore=true}` 即可。

![screen shot 2018-03-14 at 12 03 00 pm](https://user-images.githubusercontent.com/1908863/37418218-bb624e62-277f-11e8-88f5-8747a1c2e012.png)

> TOC 將會在你的 markdown 檔案保存時更新。
> 你需要保持預覽打開才能更新 TOC。

這個命令會在游標處插入如下的一行；它的選項就是下一節中的那些：

```markdown
<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->
```

## 設置

- **orderedList**
  是否使用有序清單。
- **depthFrom**、**depthTo**
  `[1~6]`，包含兩端。
- **ignoreLink**
  如果設置為 `true`，那麼 TOC 條目將不會是超連結。
- **tab**
  `TOC` 每一層的縮進。

## [TOC]

你也可以通過在你的 markdown 檔案中輸入 `[TOC]` 來創建 `TOC`。
例如：

```markdown
[TOC]

# 標題 1

## 標題 2 {ignore=true}

標題 2 將會被目錄忽略。
```

但是，**這種方式只會在預覽中顯示 TOC**，而不會修改編輯器中的內容。

## [TOC] 以及邊欄 TOC 的設置

你可以通過編寫 front-matter 來配置 `[TOC]` 和邊欄 TOC：

```markdown
---
toc:
  depth_from: 1
  depth_to: 6
  ordered: false
---
```

[➔ 導入檔案](zh-tw/file-imports.md)
