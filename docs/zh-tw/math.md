# 數學

**Markdown Preview Enhanced** 使用 [KaTeX](https://github.com/Khan/KaTeX) 或者 [MathJax](https://github.com/mathjax/MathJax) 來渲染數學表達式。

KaTeX 擁有比 MathJax 更快的性能，但是它卻少了很多 MathJax 擁有的特性。你可以查看 [KaTeX supported functions/symbols](https://khan.github.io/KaTeX/function-support.html) 來了解 KaTeX 支援哪些符號和函數。

預設情況下：

- `$...$` 或者 `\(...\)` 中的數學表達式將會在行內顯示。
- `$$...$$` 或者 `\[...\]` 或者 <code>```math</code> 中的數學表達式將會在塊內顯示。

![](https://cloud.githubusercontent.com/assets/1908863/14398210/0e408954-fda8-11e5-9eb4-562d7c0ca431.gif)

你可以在[擴充功能設定](zh-tw/usages.md?id=插件設置)中選擇數學渲染引擎以及更改數學分隔符。

MathJax 和 KaTeX 的選項在 [config.js](zh-tw/config.md) 腳本中更改：`mathjaxConfig` 被傳給 MathJax，`katexConfig` 被傳給 KaTeX。MathJax 從設定 `mathjaxScriptSrc` 的位址載入。

[➔ 圖表](zh-tw/diagrams.md)
