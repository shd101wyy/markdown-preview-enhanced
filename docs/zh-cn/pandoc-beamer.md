# Beamer 文档

## 概览

要从 **Markdown Preview Enhanced** 创建 Beamer 演示文稿，你需要在 markdown 文件中的 front-matter 里声明 `beamer_presentation` 的输出类型。  
你可以使用 `#` 和 `##` 标题标签来创建按章节划分的幻灯片（你也可以使用分割线 (`----`) 创建一张没有标题的新幻灯片）。
例如，下面是一个简单的幻灯片示例：

```markdown
---
title: "Habits"
author: John Doe
date: March 22, 2005
output: beamer_presentation
---

# In the morning

## Getting up

- Turn off alarm
- Get out of bed

## Breakfast

- Eat eggs
- Drink coffee

# In the evening

## Dinner

- Eat spaghetti
- Drink wine

---

![picture of spaghetti](images/spaghetti.jpg)

## Going to sleep

- Get in bed
- Count sheep
```

## 输出路径

你可以通过 `path` 来定义文档的输出路径。例如：

```yaml
---
title: "Habits"
output:
  beamer_presentation:
    path: /Exports/Habits.pdf
---

```

如果 `path` 没有被定义，那么文档将会在相同的文件夹下生成。

## 增量项目符号

你可以通过添加 `incremental` 选项来逐步渲染项目符号：

```yaml
---
output:
  beamer_presentation:
    incremental: true
---

```

如果你希望某些幻灯片逐步渲染项目符号，而其他幻灯片不这样，可以使用以下语法：

```markdown
> - Eat eggs
> - Drink coffee
```

## 主题

你可以使用 `theme`、`colortheme` 和 `fonttheme` 选项来指定 Beamer 主题：

```yaml
---
output:
  beamer_presentation:
    theme: "AnnArbor"
    colortheme: "dolphin"
    fonttheme: "structurebold"
---

```

## 目录

`toc` 选项指定在演示文稿的开头包含一个目录（目录中只会包含 1 级标题）。例如：

```yaml
---
output:
  beamer_presentation:
    toc: true
---

```

## 幻灯片级别

`slide_level` 选项定义用来划分单张幻灯片的标题级别。默认情况下，这个级别是文档中某处紧跟着内容而不是另一个标题的最高标题级别。可以通过显式指定 `slide_level` 来覆盖这个默认值：

```yaml
---
output:
  beamer_presentation:
    slide_level: 2
---

```

## 语法高亮

`highlight` 选项定义了高亮的样式。支持的样式包括 “default”，“tango”，“pygments”，“kate”，“monochrome”，“espresso”，“zenburn”，以及 “haddock” （设置 null 来禁用语法高亮）：

例如：

```yaml
---
title: "Habits"
output:
  beamer_presentation:
    highlight: tango
---

```

## Pandoc 参数

如果你想要使用的 pandoc 特性在上面的 YAML 选项中没有对应的等价物，你仍然可以通过传递自定义的 `pandoc_args` 来使用它们。例如：

```yaml
---
title: "Habits"
output:
  beamer_presentation:
    pandoc_args: ["--no-tex-ligatures"]
---

```

## 共享选项

如果你想要定义一组默认选项，让同一个目录中的多个文档共享，你可以在该目录中包含一个名为 `_output.yaml` 的文件。注意这个文件中不使用 YAML 分隔符，也不使用包裹的 output 对象。例如：

**\_output.yaml**

```yaml
beamer_presentation:
  toc: true
```

位于与 `_output.yaml` 相同目录中的所有文档都会继承它的选项。文档中显式定义的选项会覆盖共享选项文件中指定的选项。
