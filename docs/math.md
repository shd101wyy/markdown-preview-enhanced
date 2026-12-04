# Math

**Markdown Preview Enhanced** uses [KaTeX](https://github.com/Khan/KaTeX) or [MathJax](https://github.com/mathjax/MathJax) to render math expressions.

KaTeX is faster than MathJax, but it lacks many features that MathJax has. You can check [KaTeX supported functions/symbols](https://khan.github.io/KaTeX/function-support.html).

By default:

- Expression within `$...$` or `\(...\)` will be rendered inline.
- Expression within `$$...$$` or `\[...\]` or <code>```math</code> will be rendered in block.

![](https://cloud.githubusercontent.com/assets/1908863/14398210/0e408954-fda8-11e5-9eb4-562d7c0ca431.gif)

You can choose your math rendering method and change math delimiters from [package settings panel](usages.md?id=package-settings).

The options of MathJax and of KaTeX are changed in the [config.js](config.md) script: `mathjaxConfig` is given to MathJax, and `katexConfig` to KaTeX. MathJax is loaded from the address of the setting `mathjaxScriptSrc`.

[➔ Diagrams](diagrams.md)
