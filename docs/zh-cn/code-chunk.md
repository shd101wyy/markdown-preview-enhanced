# Code Chunk

**未来可能会有变动。**

**Markdown Preview Enhanced** 支持渲染代码的运行结果。

    ```bash {cmd}
    ls .
    ```

    ```bash {cmd=true}
    ls .
    ```

    ```javascript {cmd="node"}
    const date = Date.now()
    console.log(date.toString())
    ```

> ⚠️ **脚本运行默认是禁用的，并且需要在 VS Code 扩展的设置中显式开启才能使用**
>
> 请谨慎使用这一特性，因为它可能危及你的安全！
> 在脚本运行开启的情况下，如果有人让你打开带有恶意代码的 Markdown 文档，你的电脑就可能被入侵。
>
> 设置名称：`enableScriptExecution`
>
> 设置关闭时，code chunk 的 `run` 按钮不起任何作用，chunk 也不显示输出。

## 命令 & 快捷键

- `Markdown Preview Enhanced: Run Code Chunk` 或者 <kbd>shift-enter</kbd>
  运行你现在光标所在的一个 code chunk。
- `Markdown Preview Enhanced: Run All Code Chunks` 或者 <kbd>ctrl-shift-enter</kbd>
  运行所有的 code chunks。

## 格式

你可以按照 <code>\`\`\`lang {cmd=your_cmd opt1=value1 opt2=value2 ...}</code> 的格式来设置 code chunk 的选项。
如果一个属性的值是 `true`，那么它可以省略（例如 `{cmd hide}` 与 `{cmd=true hide=true}` 相同）。

**lang**
代码块要高亮所用的语法。
它应该放在最前面。

## 基本设置

**cmd**
要运行的命令。
如果没有提供 `cmd`，那么 `lang` 会被当作命令。

例如：

    ```python {cmd="/usr/local/bin/python3"}
    print("This will run python3 program")
    ```

**output**
`html`, `markdown`, `text`, `png`, `none`

定义如何显示代码的输出。
`html` 会把输出作为 HTML 追加。
`markdown` 会把输出作为 Markdown 解析。（这种情况下不支持 MathJax 和图表，但 KaTeX 有效）
`text` 会把输出追加到一个 `pre` 块中。
`png` 会把输出作为 `base64` 图片追加。
`none` 会隐藏输出。

例如：

    ```gnuplot {cmd=true output="html"}
    set terminal svg
    set title "Simple Plots" font ",20"
    set key left box
    set samples 50
    set style data points

    plot [-10:10] sin(x),atan(x),cos(atan(x))
    ```

![screen shot 2017-07-28 at 7 14 24 am](https://user-images.githubusercontent.com/1908863/28716734-66142a5e-7364-11e7-83dc-a66df61971dc.png)

**args**
追加到命令后面的参数。例如：

    ```python {cmd=true args=["-v"]}
    print("Verbose will be printed first")
    ```

    ```erd {cmd=true args=["-i", "$input_file", "-f", "svg"] output="html"}
      # output svg format and append as html result.
    ```

**stdin**
如果 `stdin` 被设置为 true，那么代码会作为 stdin 传入，而不是作为文件。

**hide**
`hide` 会隐藏代码块，只让输出可见。默认为 `false`。
例如：

    ```python {hide=true}
    print('you can see this output message, but not this code')
    ```

**output_first**
如果 `output_first` 被设置为 `true`，那么输出将会显示在 code chunk 之前。默认为 `false`。

**continue**
如果设置 `continue=true`，那么这个 code chunk 将会继续运行上一个 code chunk 的内容。
如果设置 `continue=id`，那么这个 code chunk 会从拥有这个 id 的 code chunk 继续。
例如：

    ```python {cmd=true id="izdlk700"}
    x = 1
    ```

    ```python {cmd=true id="izdlkdim"}
    x = 2
    ```

    ```python {cmd=true continue="izdlk700" id="izdlkhso"}
    print(x) # will print 1
    ```

**class**
如果设置 `class="class1 class2"`，那么 `class1 class2` 将会被添加到 code chunk。

- `line-numbers` 和 `numberLines` 这两个 class 会为 code chunk 显示行号。

**element**
你想把输出追加到其后的元素。
请查看下面的 **Plotly** 例子。

**run_on_save** `boolean`
当 markdown 文件被保存时，自动运行 code chunk。默认 `false`。

**modify_source** `boolean`
把 code chunk 的输出直接写入 markdown 源文件。默认 `false`。

**id**
code chunk 的 `id`。如果使用了 `continue`，这个选项会很有用。

## 宏

- **input_file**
  `input_file` 会在你的 markdown 文件所在的目录下自动生成，被拷贝到 `input_file` 的代码运行结束之后它就会被删除。
  默认条件下，它被作为程序运行的最后一个参数。
  但是，如果你想要改变 `input_file` 在你的 `args` 中的位置，你可以使用 `$input_file` 宏。例如：

      ```program {cmd=true args=["-i", "$input_file", "-o", "./output.png"]}
      ...your code here
      ```

## Matplotlib

如果设置 `matplotlib=true`，那么你的 python code chunk 将会在你的预览中绘制图像。
例如：

    ```python {cmd=true matplotlib=true}
    import matplotlib.pyplot as plt
    plt.plot([1,2,3, 4])
    plt.show() # show figure
    ```

![screen shot 2017-07-28 at 7 12 50 am](https://user-images.githubusercontent.com/1908863/28716704-4009d43a-7364-11e7-9e46-889f961e5afd.png)

## LaTeX

Markdown Preview Enhanced 也支持 `LaTeX` 编译。
在使用这个特性之前，你需要先安装好 [pdf2svg](zh-cn/extra.md?id=安装-pdf2svg) 以及 [LaTeX engine](zh-cn/extra.md?id=安装-latex-distribution)。
然后你就可以很简单的利用 code chunk 编写 LaTeX 了：

    ```latex {cmd=true}
    \documentclass{standalone}
    \begin{document}
      Hello world!
    \end{document}
    ```

![screen shot 2017-07-28 at 7 15 16 am](https://user-images.githubusercontent.com/1908863/28716762-8686d980-7364-11e7-9669-71138cb2e6e7.png)

### LaTeX 输出设置

**latex_zoom**
如果设置了 `latex_zoom=num`，那么输出结果将会被缩放 `num` 倍。

**latex_width**
输出结果的宽度。

**latex_height**
输出结果的高度。

**latex_engine**
用来编译 `tex` 文件的 latex 引擎。默认使用 `pdflatex`。

### TikZ 例子

绘制 `tikz` 图形时推荐使用 `standalone`。
![screen shot 2017-07-14 at 11 27 56 am](https://user-images.githubusercontent.com/1908863/28221069-8113a5b0-6887-11e7-82fa-23dd68f2be82.png)

## Plotly

Markdown Preview Enhanced 让你可以轻松地绘制 [Plotly](https://plot.ly/) 图形。
例如：
![screen shot 2017-10-20 at 10 41 25 am](https://user-images.githubusercontent.com/1908863/31829580-526a0c06-b583-11e7-82f2-09ea7a0b9672.png)

- 第一行中的 `@import "plotly.min.js"` 使用了 [文件引用](zh-cn/file-imports.md) 的特性来引入一个 JavaScript 文件。为此，请从 [plotly.js](https://github.com/plotly/plotly.js) 把这个文件下载到工作区中。JavaScript 文件的引入需要设置 `enableScriptExecution` 和 `enablePreviewScripts`；来自网络的脚本不会被加载。
- 接着我们创建了一个 `javascript` code chunk。

## Demo

下面的例子展示了如何利用 [erd](https://github.com/BurntSushi/erd) 库绘制实体关系图（ER diagram）。

    ```erd {cmd=true output="html" args=["-i", "$input_file" "-f", "svg"]}

    [Person]
    *name
    height
    weight
    +birth_location_id

    [Location]
    *id
    city
    state
    country

    Person *--1 Location
    ```

`erd {cmd=true output="html" args=["-i", "$input_file", "-f", "svg"]}`

- `erd` 是我们要使用的程序。（_你需要先安装好这个程序_）
- `output="html"` 表示我们会把运行结果作为 `html` 追加。
- `args` 字段显示我们将要使用的参数。

然后我们就可以点击预览中的 `run` 按钮来运行代码。

![erd](https://user-images.githubusercontent.com/1908863/28221395-bcd0bd76-6888-11e7-8c6e-925e228d02cc.gif)

## 展示

**bash**
![Screen Shot 2016-09-24 at 1.41.06 AM](https://i.imgur.com/v5Y7juh.png)

**gnuplot with svg output**
![Screen Shot 2016-09-24 at 1.44.14 AM](https://i.imgur.com/S93g7Tk.png)

## 局限

- 暂时不能在 `ebook` 工作。
- `pandoc document export` 中可能会有问题。

[➔ 幻灯片制作](zh-cn/presentation.md)
