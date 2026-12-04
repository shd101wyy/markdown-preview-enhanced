# Code Chunk

**未來可能會有變動**

**Markdown Preview Enhanced** 支援渲染代碼的運行結果。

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

> ⚠️ **腳本運行預設是關閉的，需要在 VS Code 擴充功能的設定中明確開啟才能使用**
>
> 請小心使用這一特性，因為它很有可能造成安全問題！
> 當你的腳本運行設置是開啟的，你的電腦很有可能被黑客攻擊，如果有人使你運行了 Markdown 文檔中的惡意代碼。
>
> 設置名稱： `enableScriptExecution`
>
> 當設定關閉時，code chunk 的 `run` 按鈕不會有任何作用，chunk 也不會顯示輸出。

## 命令 & 快捷鍵

- `Markdown Preview Enhanced: Run Code Chunk` 或者 <kbd>shift-enter</kbd>
  運行你現在光標所在的一個 code chunk。
- `Markdown Preview Enhanced: Run All Code Chunks` 或者 <kbd>ctrl-shift-enter</kbd>
  運行所有的 code chunks。

## 格式

你可以通過以下形式來設置 code chunk：<code>\`\`\`lang {cmd=your_cmd opt1=value1 opt2=value2 ...}</code>。
當某個屬性的值為 `true` 時，可以省略該值（例如 `{cmd hide}` 與 `{cmd=true hide=true}` 相同）。

**lang**
代碼塊要高亮的語法。
它應該放在最前面。

## 基本設置

**cmd**
要執行的命令。
如果沒有提供 `cmd`，那麼 `lang` 會被視為命令。

例如：

    ```python {cmd="/usr/local/bin/python3"}
    print("This will run python3 program")
    ```

**output**
`html`、`markdown`、`text`、`png`、`none`

定義如何呈現代碼輸出。
`html` 會把輸出作為 html 附加。
`markdown` 會把輸出解析為 markdown。（這種情況下不支援 MathJax 和圖表，但 KaTeX 可以運作）
`text` 會把輸出附加到 `pre` 塊。
`png` 會把輸出作為 `base64` 圖片附加。
`none` 會隱藏輸出。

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
附加到命令後面的參數。例如：

    ```python {cmd=true args=["-v"]}
    print("Verbose will be printed first")
    ```

    ```erd {cmd=true args=["-i", "$input_file", "-f", "svg"] output="html"}
    # output svg format and append as html result.
    ```

**stdin**
如果 `stdin` 被設為 true，那麼代碼會以 stdin 傳入，而不是以檔案傳入。

**hide**
`hide` 會隱藏 code chunk，只留下可見的輸出。預設：`false`
例如：

    ```python {hide=true}
    print('you can see this output message, but not this code')
    ```

**output_first**
如果把 `output_first` 設為 `true`，輸出會顯示在 code chunk 之前。預設：`false`

**continue**
如果設定 `continue=true`，這個 code chunk 會從上一個 code chunk 繼續。
如果設定 `continue=id`，這個 code chunk 會從該 id 的 code chunk 繼續。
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
如果設定 `class="class1 class2"`，`class1 class2` 會被加到 code chunk。

- `line-numbers` 和 `numberLines` class 會為 code chunk 顯示行號。

**element**
你想要附加在其後的元素。
請查看下面的 **Plotly** 例子。

**run_on_save** `boolean`
當 markdown 檔案被保存時運行 code chunk。預設 `false`。

**modify_source** `boolean`
把 code chunk 的輸出直接插入 markdown 原始檔案。預設 `false`。

**id**
Code chunk 的 `id`。如果使用了 `continue`，這個選項會很有用。

## 宏

- **input_file**
  `input_file` 會自動生成在你的 markdown 檔案的目錄下，你的 code chunk 中的代碼會被複製到 `input_file`，並且它會在 code chunk 運行結束後被自動刪除。
  預設條件下，它被作為程式運行的最後一個參數。
  但是，如果你想要改變 `input_file` 在你的 `args` 中的位置，你可以使用 `$input_file` 宏。例如：


    ```program {cmd=true args=["-i", "$input_file", "-o", "./output.png"]}
    ...your code here
    ```

## Matplotlib

如果設定 `matplotlib=true`，python code chunk 會在你的預覽中行內繪製圖表。
例如：

    ```python {cmd=true matplotlib=true}
    import matplotlib.pyplot as plt
    plt.plot([1,2,3, 4])
    plt.show() # show figure
    ```

![screen shot 2017-07-28 at 7 12 50 am](https://user-images.githubusercontent.com/1908863/28716704-4009d43a-7364-11e7-9e46-889f961e5afd.png)

## LaTeX

Markdown Preview Enhanced 也支援 `LaTeX` 編譯。
在使用這個特性之前，你需要先安裝好 [pdf2svg](zh-tw/extra.md?id=安裝-pdf2svg) 以及 [LaTeX engine](zh-tw/extra.md?id=安裝-latex-distribution)。
然後你就可以很簡單的利用 code chunk 編寫 LaTeX 了：

    ```latex {cmd=true}
    \documentclass{standalone}
    \begin{document}
       Hello world!
    \end{document}
    ```

![screen shot 2017-07-28 at 7 15 16 am](https://user-images.githubusercontent.com/1908863/28716762-8686d980-7364-11e7-9669-71138cb2e6e7.png)

### LaTeX 輸出設置

**latex_zoom**
如果設置了 `latex_zoom=num`，那麼輸出結果將會被縮放 `num` 倍。

**latex_width**
輸出結果的寬度。

**latex_height**
輸出結果的高度。

**latex_engine**
就會被用來編譯 `tex` 檔案的 latex 引擎。預設下 `pdflatex` 是被使用的。

### TikZ 例子

推薦使用 `standalone` 繪製 `tikz` 圖表。
![screen shot 2017-07-14 at 11 27 56 am](https://user-images.githubusercontent.com/1908863/28221069-8113a5b0-6887-11e7-82fa-23dd68f2be82.png)

## Plotly

Markdown Preview Enhanced 讓你可以輕鬆繪製 [Plotly](https://plot.ly/) 圖表。
例如：
![screen shot 2017-10-20 at 10 41 25 am](https://user-images.githubusercontent.com/1908863/31829580-526a0c06-b583-11e7-82f2-09ea7a0b9672.png)

- 第一行的 `@import "plotly.min.js"` 使用了 [檔案引用](zh-tw/file-imports.md) 的特性來引用一個 JavaScript 檔案。為此，請從 [plotly.js](https://github.com/plotly/plotly.js) 把檔案下載到工作區中。JavaScript 檔案的引用需要設定 `enableScriptExecution` 和 `enablePreviewScripts`；來自網路的腳本不會被載入。
- 接著我們創建了 `javascript` code chunk。

## Demo

下面的例子展示了如何利用 [erd](https://github.com/BurntSushi/erd) 庫繪製實體關係圖（ER diagram）。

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

- `erd` 是我們將要用到的程式。 (_當然你得先安裝好這個程式_)
- `output="html"` 意味著代碼的輸出結果將會被視作為 `html`。
- `args` 顯示了我們將要用到的參數。

接著我們點擊 `run` 按鈕來運行我們的代碼。

![erd](https://user-images.githubusercontent.com/1908863/28221395-bcd0bd76-6888-11e7-8c6e-925e228d02cc.gif)

## 展示

**bash**
![Screen Shot 2016-09-24 at 1.41.06 AM](https://i.imgur.com/v5Y7juh.png)

**gnuplot with svg output**
![Screen Shot 2016-09-24 at 1.44.14 AM](https://i.imgur.com/S93g7Tk.png)

## 局限

- 暫時不能在 `ebook` 工作。
- `pandoc document export` 中可能會有問題。

[➔ 幻燈片制作](zh-tw/presentation.md)
