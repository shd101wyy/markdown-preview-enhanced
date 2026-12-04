# RTF 文档

## 概览

创建 RTF 文档，你需要在 markdown 文件中的 front-matter 里声明 `rtf_document` 的输出类型：

```yaml
---
title: "Habits"
author: John Doe
date: March 22, 2005
output: rtf_document
---

```

## 输出路径

你可以通过 `path` 来定义文档的输出路径。例如：

```yaml
---
title: "Habits"
output:
  rtf_document:
    path: /Exports/Habits.rtf
---

```

如果 `path` 没有被定义，那么 RTF 将会在相同的文件夹下生成。

## 目录

你可以通过 `toc` 选项来添加目录，以及 `toc_depth` 来控制目录的等级。例如：

```yaml
---
title: "Habits"
output:
  rtf_document:
    toc: true
    toc_depth: 2
---

```

如果目录深度没有被显式指定，那么默认为 3（意味着等级 1、2 和 3 的标题都会被包含在目录中）。

_注意：_ 这个 TOC 和用 **Markdown Preview Enhanced** `<!-- toc -->` 生成的是不同的。

## Pandoc 参数

如果你想要使用的 pandoc 特性在上面的 YAML 选项中没有对应的等价物，你仍然可以通过传递自定义的 `pandoc_args` 来使用它们。例如：

```yaml
---
title: "Habits"
output:
  rtf_document:
    pandoc_args: ["--csl", "/var/csl/acs-nano.csl"]
---

```

## 共享选项

如果你想要定义一组默认选项，让同一个目录中的多个文档共享，你可以在该目录中包含一个名为 `_output.yaml` 的文件。注意这个文件中不使用 YAML 分隔符，也不使用包裹的 output 对象。例如：

**\_output.yaml**

```yaml
rtf_document:
  toc: true
```

位于与 `_output.yaml` 相同目录中的所有文档都会继承它的选项。文档中显式定义的选项会覆盖共享选项文件中指定的选项。
