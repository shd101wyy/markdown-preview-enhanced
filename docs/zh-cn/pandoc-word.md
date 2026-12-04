# Word 文档

## 概览

创建 Word 文档，你需要在 markdown 文件中的 front-matter 里声明 word_document 的输出类型：

```yaml
---
title: "Habits"
author: John Doe
date: March 22, 2005
output: word_document
---

```

## 输出路径

你可以通过 `path` 来定义文档的输出路径。例如：

```yaml
---
title: "Habits"
output:
  word_document:
    path: /Exports/Habits.docx
---

```

如果 `path` 没有被定义，那么 Word 将会在相同的文件夹下生成。

## 语法高亮

你可以使用 `highlight` 选项来控制语法高亮的主题。例如：

```yaml
---
title: "Habits"
output:
  word_document:
    highlight: "tango"
---

```

## 样式参考

使用指定的文件作为生成 docx 文件时的样式参考。为了获得最佳效果，参考 docx 应该是用 pandoc 生成的 docx 文件的修改版本。参考 docx 的内容会被忽略，但它的样式表和文档属性（包括页边距、页面大小、页眉和页脚）会被用于新的 docx。如果命令行中没有指定参考 docx，pandoc 会在用户数据目录中查找名为 `reference.docx` 的文件（参见 --data-dir）。如果也没有找到这个文件，就会使用合理的默认值。

```yaml
---
title: "Habits"
output:
  word_document:
    reference_docx: mystyles.docx
---

```

## Pandoc 参数

如果你想要使用的 pandoc 特性在上面的 YAML 选项中没有对应的等价物，你仍然可以通过传递自定义的 `pandoc_args` 来使用它们。例如：

```yaml
---
title: "Habits"
output:
  word_document:
    pandoc_args: ["--csl", "/var/csl/acs-nano.csl"]
---

```

## 共享选项

如果你想要定义一组默认选项，让同一个目录中的多个文档共享，你可以在该目录中包含一个名为 `_output.yaml` 的文件。注意这个文件中不使用 YAML 分隔符，也不使用包裹的 output 对象。例如：

**\_output.yaml**

```yaml
word_document:
  highlight: zenburn
```

位于与 `_output.yaml` 相同目录中的所有文档都会继承它的选项。文档中显式定义的选项会覆盖共享选项文件中指定的选项。
