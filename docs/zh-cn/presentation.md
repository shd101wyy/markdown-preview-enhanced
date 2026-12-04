# 幻灯片制作

![screen shot 2017-07-14 at 12 33 14 pm](https://user-images.githubusercontent.com/1908863/28223480-2c61461c-6891-11e7-9389-5adec0588c32.png)

Markdown Preview Enhanced 使用 [reveal.js](https://github.com/hakimel/reveal.js) 来渲染漂亮的幻灯片。

[点击这里](https://shd101wyy.github.io/markdown-preview-enhanced/presentation-intro.html) 查看相关的介绍（**推荐**）。它就是幻灯片 [`presentation-intro.md`](presentation-intro.md) 导出为 HTML 后的结果。

![presentation](https://user-images.githubusercontent.com/1908863/28202176-caf103c4-6839-11e7-8776-942679f3698b.gif)

## 幻灯片

运行 `Markdown Preview Enhanced: Insert New Slide` 命令，或者自己书写标记：`<!-- slide -->` 注释之后的所有内容就是一张幻灯片。文件中只要有一张幻灯片，预览就会变成幻灯片。

```markdown
<!-- slide -->

你的幻灯片写在这里……

<!-- slide -->

## 第二张幻灯片
```

- 第一个 `<!-- slide -->` 之前的内容不会显示。
- `<!-- slide vertical=true -->` 生成一张位于前一张幻灯片下方的幻灯片。
- 在预览中按 <kbd>esc</kbd> 可以一次看到所有幻灯片。

## Presentation Front-Matter

你可以通过 front-matter 来设置你的幻灯片。  
你需要将你的设置写在 `presentation` 部分下。  
例如：

```markdown
---
presentation:
  width: 800
  height: 600
---

<!-- slide -->

在这里编写你的幻灯片……
```

上面的幻灯片将会是 `800x600` 的大小。

### 设置

整个 `presentation` 块会被传给 reveal.js，所以 [reveal.js](https://revealjs.com/config/) 的每个选项都可以使用。例如：

```yaml
---
presentation:
  # presentation 主题
  # === 可选的主题 ===
  # "beige.css"
  # "black.css"
  # "black-contrast.css"
  # "blood.css"
  # "dracula.css"
  # "league.css"
  # "moon.css"
  # "night.css"
  # "serif.css"
  # "simple.css"
  # "sky.css"
  # "solarized.css"
  # "vscode.css"
  # "white.css"
  # "white-contrast.css"
  # "none.css"
  theme: white.css

  # The "normal" size of the presentation, aspect ratio will be preserved
  # when the presentation is scaled to fit different resolutions. Can be
  # specified using percentage units.
  width: 960
  height: 700

  # Factor of the display size that should remain empty around the content
  margin: 0.1

  # Bounds for smallest/largest possible scale to apply to content
  minScale: 0.2
  maxScale: 1.5

  # Display controls in the bottom right corner
  controls: true

  # Display a presentation progress bar
  progress: true

  # Display the page number of the current slide
  slideNumber: false

  # Push each slide change to the browser history
  history: false

  # Enable keyboard shortcuts for navigation
  keyboard: true

  # Enable the slide overview mode
  overview: true

  # Vertical centering of slides
  center: true

  # Enables touch navigation on devices with touch input
  touch: true

  # Loop the presentation
  loop: false

  # Change the presentation direction to be RTL
  rtl: false

  # Randomizes the order of slides each time the presentation loads
  shuffle: false

  # Turns fragments on and off globally
  fragments: true

  # Flags if the presentation is running in an embedded mode,
  # i.e. contained within a limited portion of the screen
  embedded: false

  # Flags if we should show a help overlay when the questionmark
  # key is pressed
  help: true

  # Show the speaker notes to all viewers.
  # In a PDF export, "separate-page" prints the notes on pages of their own.
  showNotes: false

  # Number of milliseconds between automatically proceeding to the
  # next slide, disabled when set to 0, this value can be overwritten
  # by using a data-autoslide attribute on your slides
  autoSlide: 0

  # Stop auto-sliding after user input
  autoSlideStoppable: true

  # Enable slide navigation via mouse wheel
  mouseWheel: false

  # Opens links in an iframe preview overlay
  previewLinks: false

  # Transition style
  transition: "slide" # none/fade/slide/convex/concave/zoom

  # Transition speed
  transitionSpeed: "default" # default/fast/slow

  # Transition style for full page slide backgrounds
  backgroundTransition: "fade" # none/fade/slide/convex/concave/zoom

  # Number of slides away from the current that are visible
  viewDistance: 3

  # Parallax background image
  parallaxBackgroundImage: "" # e.g. "https://s3.amazonaws.com/hakim-static/reveal-js/reveal-parallax-1.jpg"

  # Parallax background size
  parallaxBackgroundSize: "" # CSS syntax, e.g. "2100px 900px" - currently only pixels are supported (don't use % or auto)

  # Number of pixels to move the parallax background per slide
  # - Calculated automatically unless specified
  # - Set to 0 to disable movement along an axis
  parallaxBackgroundHorizontal: 200
  parallaxBackgroundVertical: 50

  # Load the plugin of the speaker notes into the HTML export,
  # so that the "s" key opens the window of the speaker
  enableSpeakerNotes: false
---

```

主题也可以在预览的右键菜单中修改（`Reveal.js Theme`）；它会修改设置 `revealjsTheme`。

## 自定义幻灯片样式

你可以像这样为一个特定的幻灯片添加 `id` 和 `class`：

```markdown
<!-- slide id="my-id" class="my-class1 my-class2" -->
```

其他的属性也会被写到幻灯片上。reveal.js 从这些属性中读取幻灯片的背景、切换方式和演讲者备注：

```markdown
<!-- slide data-background-image="/assets/cover.jpg" data-transition="zoom" -->
```

或者你也可以自定义第 `nth` 个幻灯片，编写你的 `less` 如下：

```less
.markdown-preview.markdown-preview {
  // 自定义 presentation 样式
  .reveal .slides {
    // 修改所有幻灯片
  }

  .slides > section:nth-child(1) {
    // 修改 `第 1 个幻灯片`
  }
}
```

## 分步显示（Fragments）与演讲者备注

一个逐项显示的列表这样标记：

```markdown
- 第一点 <!-- .element: class="fragment" -->
- 第二点
- 第三点
```

演讲者备注可以写成幻灯片的属性，或者写成幻灯片中 `aside` 元素的 Markdown：

```markdown
<!-- slide data-notes="Say hello first." -->

<!-- slide -->

<aside class="notes" data-markdown>

这些**备注**只有演讲者可以看到。

</aside>

## 幻灯片
```

预览不会显示备注。导出时会用到它们：HTML 导出在 `enableSpeakerNotes` 开启时会在演讲者的窗口中显示它们；PDF 导出在设置了 `showNotes` 时会打印它们。

## 导出

- `Export` → `HTML (offline)` 会写出一个包含整个幻灯片演示的文件。在浏览器中打开它即可放映。
- `Export` → `Chrome (Puppeteer)` → `PDF` 会为每张幻灯片打印一页。
- `PDF (Prince)` 不能打印幻灯片。它会给出一个链接来代替：在 Chrome 中打开它，然后从那里打印页面。
- [pandoc](zh-cn/pandoc.md) 导出会把幻灯片标记略去，而 [eBook](zh-cn/ebook.md) 导出也不会把文件做成幻灯片。

[➔ Pandoc](zh-cn/pandoc.md)
