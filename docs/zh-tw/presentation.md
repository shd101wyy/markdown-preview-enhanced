# 幻燈片制作

![screen shot 2017-07-14 at 12 33 14 pm](https://user-images.githubusercontent.com/1908863/28223480-2c61461c-6891-11e7-9389-5adec0588c32.png)

Markdown Preview Enhanced 使用 [reveal.js](https://github.com/hakimel/reveal.js) 來渲染漂亮的幻燈片。

[點擊這裡](https://shd101wyy.github.io/markdown-preview-enhanced/presentation-intro.html)查看相關的介紹（**推薦**）。它是把幻燈片 [`presentation-intro.md`](presentation-intro.md) 導出成 HTML 後的結果。

![presentation](https://user-images.githubusercontent.com/1908863/28202176-caf103c4-6839-11e7-8776-942679f3698b.gif)

## 幻燈片

執行 `Markdown Preview Enhanced: Insert New Slide`，或者自己寫下標記：`<!-- slide -->` 註解之後的所有內容就是一張幻燈片。檔案中一旦有了幻燈片，預覽就會變成幻燈片。

```markdown
<!-- slide -->

在這裡編寫你的幻燈片……

<!-- slide -->

## 第二張幻燈片
```

- 第一個 `<!-- slide -->` 之前的內容不會顯示。
- `<!-- slide vertical=true -->` 會建立一張位於前一張幻燈片下方的幻燈片。
- 在預覽中按 <kbd>esc</kbd> 可以一次看到所有幻燈片。

## Presentation Front-Matter

你可以透過在 markdown 檔案中添加 front-matter 來配置你的幻燈片。  
你需要把設定寫在 `presentation` 部分之下。  
例如：

```markdown
---
presentation:
  width: 800
  height: 600
---

<!-- slide -->

在這裡編寫你的幻燈片……
```

上面的幻燈片會有 `800x600` 的大小。

### 設置

整個 `presentation` 區塊會被傳給 reveal.js，所以 [reveal.js 的每一個選項](https://revealjs.com/config/)都有效。例如：

```yaml
---
presentation:
  # presentation 主題
  # === 可選的主題 ===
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

  # presentation 的「正常」大小。當 presentation 被縮放以適應
  # 不同的解析度時，會保持長寬比。可以使用百分比單位。
  width: 960
  height: 700

  # 顯示大小中應該在內容周圍留空的比例
  margin: 0.1

  # 內容可套用的最小／最大縮放範圍
  minScale: 0.2
  maxScale: 1.5

  # 在右下角顯示控制按鈕
  controls: true

  # 顯示 presentation 進度條
  progress: true

  # 顯示目前幻燈片的頁碼
  slideNumber: false

  # 把每次幻燈片變更推入瀏覽器歷史
  history: false

  # 啟用導航用的鍵盤快捷鍵
  keyboard: true

  # 啟用幻燈片總覽模式
  overview: true

  # 幻燈片垂直置中
  center: true

  # 在有觸控輸入的裝置上啟用觸控導航
  touch: true

  # 循環播放 presentation
  loop: false

  # 把 presentation 的方向改為 RTL
  rtl: false

  # 每次載入 presentation 時隨機排列幻燈片的順序
  shuffle: false

  # 全域開關 fragments
  fragments: true

  # 表示 presentation 是否以嵌入模式執行，
  # 即包含在螢幕的有限區域內
  embedded: false

  # 表示按下問號鍵時是否顯示幫助浮層
  help: true

  # 向所有觀眾顯示演講者備註。
  # 在 PDF 導出中，"separate-page" 會把備註列印在單獨的頁面上。
  showNotes: false

  # 自動前進到下一張幻燈片之間的毫秒數，
  # 設為 0 時停用；可以使用幻燈片上的
  # data-autoslide 屬性覆寫這個值
  autoSlide: 0

  # 使用者輸入後停止自動前進
  autoSlideStoppable: true

  # 啟用透過滑鼠滾輪導航幻燈片
  mouseWheel: false

  # 在 iframe 預覽浮層中打開連結
  previewLinks: false

  # 轉場樣式
  transition: "slide" # none/fade/slide/convex/concave/zoom

  # 轉場速度
  transitionSpeed: "default" # default/fast/slow

  # 整頁幻燈片背景的轉場樣式
  backgroundTransition: "fade" # none/fade/slide/convex/concave/zoom

  # 距離目前幻燈片多少張之內是可見的
  viewDistance: 3

  # 視差背景圖片
  parallaxBackgroundImage: "" # e.g. "https://s3.amazonaws.com/hakim-static/reveal-js/reveal-parallax-1.jpg"

  # 視差背景大小
  parallaxBackgroundSize: "" # CSS 語法，例如 "2100px 900px" - 目前只支援像素（不要使用 % 或 auto）

  # 每張幻燈片視差背景移動的像素數
  # - 未指定時自動計算
  # - 設為 0 可停用沿某一軸的移動
  parallaxBackgroundHorizontal: 200
  parallaxBackgroundVertical: 50

  # 把演講者備註的外掛載入 HTML 導出，
  # 這樣按 "s" 鍵就能打開演講者的視窗
  enableSpeakerNotes: false
---

```

主題也可以從預覽的右鍵選單（`Reveal.js Theme`）更改；它會更改設定 `revealjsTheme`。

## 自定義幻燈片樣式

你可以像這樣給特定的幻燈片添加 `id` 以及 `class`：

```markdown
<!-- slide id="my-id" class="my-class1 my-class2" -->
```

其他屬性也會被寫到幻燈片上。reveal.js 會從這些屬性讀取幻燈片的背景、轉場和演講者備註：

```markdown
<!-- slide data-background-image="/assets/cover.jpg" data-transition="zoom" -->
```

或者如果你只想自定義第 `nth` 張幻燈片，可以像這樣修改你的 `less` 檔案：

```less
.markdown-preview.markdown-preview {
  // 自定義 presentation 樣式
  .reveal .slides {
    // 修改所有幻燈片
  }

  .slides > section:nth-child(1) {
    // 修改 `第 1 個幻燈片`
  }
}
```

## Fragments 與演講者備註

若要讓一個清單的項目逐一出現，標記方式如下：

```markdown
- 第一個要點 <!-- .element: class="fragment" -->
- 第二個要點
- 第三個要點
```

演講者的備註可以寫成幻燈片的屬性，或者寫成幻燈片中 `aside` 裡的 Markdown：

```markdown
<!-- slide data-notes="先向大家問好。" -->

<!-- slide -->

<aside class="notes" data-markdown>

這些**備註**僅供演講者查看。

</aside>

## 這張幻燈片
```

預覽不會顯示備註。備註會被各種導出使用：開啟 `enableSpeakerNotes` 時，HTML 導出會在演講者的視窗中顯示它們；設定了 `showNotes` 時，PDF 導出會把它們列印出來。

## 導出

- `Export` → `HTML (offline)` 會寫出一個包含整個幻燈片的檔案。在瀏覽器中打開它即可進行展示。
- `Export` → `Chrome (Puppeteer)` → `PDF` 每張幻燈片列印一頁。
- `PDF (Prince)` 無法列印幻燈片。它會給出一個連結代替：在 Chrome 中打開它，再從那裡列印頁面。
- [pandoc](zh-tw/pandoc.md) 導出會省略幻燈片標記，而 [eBook](zh-tw/ebook.md) 導出不會把檔案做成幻燈片。

[➔ Pandoc](zh-tw/pandoc.md)
