# Presentation Writer

![screen shot 2017-07-14 at 12 33 14 pm](https://user-images.githubusercontent.com/1908863/28223480-2c61461c-6891-11e7-9389-5adec0588c32.png)

Markdown Preview Enhanced uses [reveal.js](https://github.com/hakimel/reveal.js) to render beautiful presentations.

[Click here](https://shd101wyy.github.io/markdown-preview-enhanced/presentation-intro.html) to see the introduction (**Recommended**). It is the presentation [`presentation-intro.md`](presentation-intro.md), exported to HTML.

![presentation](https://user-images.githubusercontent.com/1908863/28202176-caf103c4-6839-11e7-8776-942679f3698b.gif)

## Slides

Run `Markdown Preview Enhanced: Insert New Slide`, or write the marker yourself: everything that follows a `<!-- slide -->` comment is one slide. The preview turns into the presentation as soon as the file has a slide.

```markdown
<!-- slide -->

Your slides go here...

<!-- slide -->

## The second slide
```

- What comes before the first `<!-- slide -->` is not shown.
- `<!-- slide vertical=true -->` makes a slide that lies below the slide before it.
- Press <kbd>esc</kbd> in the preview to see all the slides at once.

## Presentation Front-Matter

You can configure your presentation by adding front-matter to your markdown file.  
You need to write your settings under `presentation` section.  
For example:

```markdown
---
presentation:
  width: 800
  height: 600
---

<!-- slide -->

Your slides goes here...
```

The presentation above will has size `800x600`

### Settings

The whole `presentation` block is given to reveal.js, so every [option of reveal.js](https://revealjs.com/config/) works. For example:

```yaml
---
presentation:
  # presentation theme
  # === available themes ===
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

The theme can also be changed for the workspace from the context menu of the preview (`Reveal.js Theme`), or by the setting `revealjsTheme`.

## Customize Slide Style

You can add `id` and `class` to a specific slide like this:

```markdown
<!-- slide id="my-id" class="my-class1 my-class2" -->
```

Every other attribute is written to the slide too. reveal.js reads the background, the transition and the speaker notes of a slide from such attributes:

```markdown
<!-- slide data-background-image="/assets/cover.jpg" data-transition="zoom" -->
```

Or if you only want to customize `nth` slide, modify your `less` file like this:

```less
.markdown-preview.markdown-preview {
  // custom presentation style
  .reveal .slides {
    // modify all slides
  }

  .slides > section:nth-child(1) {
    // this will modify `the first slide`
  }
}
```

## Fragments and Speaker Notes

A list whose items appear one after the other is marked like this:

```markdown
- The first point <!-- .element: class="fragment" -->
- The second point
- The third point
```

The notes of the speaker are written as an attribute of the slide, or as Markdown in an `aside` of the slide:

```markdown
<!-- slide data-notes="Say hello first." -->

<!-- slide -->

<aside class="notes" data-markdown>

These **notes** are for the speaker only.

</aside>

## The slide
```

The preview does not show the notes. They are used by the exports: an HTML export shows them in the window of the speaker when `enableSpeakerNotes` is on, and a PDF export prints them when `showNotes` is set.

## Export

- `Export` → `HTML (offline)` writes one file that holds the whole presentation. Open it in a browser to present.
- `Export` → `Chrome (Puppeteer)` → `PDF` prints one page per slide.
- `PDF (Prince)` cannot print a presentation. It gives a link instead: open it in Chrome and print the page from there.
- The [pandoc](pandoc.md) export leaves the slide markers out, and the [eBook](ebook.md) export does not make a presentation of the file.

[➔ Pandoc](pandoc.md)
