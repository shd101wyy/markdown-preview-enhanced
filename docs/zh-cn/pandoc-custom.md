# 自定义文档

## 概览

**Custom Document** 给予你 `pandoc` 的所有力量。  
创建自定义文档，你需要在 markdown 文件中的 front-matter 里声明 `custom_document` 的输出类型，并且 `path` 项是**必须**被定义的：

下面的是一个展示了类似于 [PDF 文档导出](zh-cn/pdf.md) 的例子：

```yaml
---
title: "Habits"
author: John Doe
date: March 22, 2005
output:
  custom_document:
    path: /Exports/test.pdf
    toc: true
---

```

下面的是一个展示了类似于 [beamer presentation](zh-cn/pandoc-beamer.md) 的例子：

```yaml
---
title: "Habits"
author: John Doe
date: March 22, 2005
output:
  custom_document:
    path: /Exports/test.pdf
    pandoc_args: ["-t", "beamer"]
---

```

## Pandoc 参数

如果你想要使用的 pandoc 特性在上面的 YAML 选项中没有对应的等价物，你仍然可以通过传递自定义的 `pandoc_args` 来使用它们。例如：

```yaml
---
title: "Habits"
output:
  custom_document:
    path: /Exports/test.pdf
    pandoc_args: ["--no-tex-ligatures"]
---

```

## 共享选项

如果你想要定义一组默认选项，让同一个目录中的多个文档共享，你可以在该目录中包含一个名为 `_output.yaml` 的文件。注意这个文件中不使用 YAML 分隔符，也不使用包裹的 output 对象。例如：

**\_output.yaml**

```yaml
custom_document:
  toc: true
  highlight: zenburn
```

位于与 `_output.yaml` 相同目录中的所有文档都会继承它的选项。文档中显式定义的选项会覆盖共享选项文件中指定的选项。
