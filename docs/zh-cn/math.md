# 数学

**Markdown Preview Enhanced** 使用 [KaTeX](https://github.com/Khan/KaTeX) 或者 [MathJax](https://github.com/mathjax/MathJax) 来渲染数学表达式。

KaTeX 拥有比 MathJax 更快的性能，但是它却少了很多 MathJax 拥有的特性。你可以查看 [KaTeX supported functions/symbols](https://khan.github.io/KaTeX/function-support.html) 来了解 KaTeX 支持那些符号和函数。

默认下的分隔符：

- `$...$` 或者 `\(...\)` 中的数学表达式将会在行内显示。
- `$$...$$` 或者 `\[...\]` 或者 <code>```math</code> 中的数学表达式将会在块内显示。

![](https://cloud.githubusercontent.com/assets/1908863/14398210/0e408954-fda8-11e5-9eb4-562d7c0ca431.gif)

你可以在 [插件设置中](zh-cn/usages.md?id=插件设置) 选择数学渲染引擎以及分隔符。

MathJax 和 KaTeX 的选项在 [config.js](zh-cn/config.md) 脚本中更改：`mathjaxConfig` 会交给 MathJax，`katexConfig` 会交给 KaTeX。MathJax 从设置 `mathjaxScriptSrc` 所指的地址加载。

[➔ 图表](zh-cn/diagrams.md)
