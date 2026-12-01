# void

Write notes in Markdown and publish them as a site drawn with dots, dark or light as the reader's system asks, or as the reader picks with the switch of the header. A grid of dots sits behind a figure or an equation, a dotted line runs from a title to its date, and a row of squares shows where a note is in its series. Each note ends with the notes nearest to it. Pages load no script file and no web font: the only script is a few inline lines that remember the dark or light choice.

[Demo](https://1eedaegon.github.io/zola-theme-void/) · [Install](https://github.com/1eedaegon/zola-theme-void#install) · [Write a note](https://github.com/1eedaegon/zola-theme-void#write-a-note) · [Configure](https://github.com/1eedaegon/zola-theme-void#configure) · [한국어](https://github.com/1eedaegon/zola-theme-void/blob/main/README.ko.md)

![The homepage of the void theme](screenshot.png)

## Install

Add the theme to a site built with Zola 0.23 or later. The templates also build with the development version of Zola, where a page and a section are both named `current`.

```sh
git submodule add https://github.com/1eedaegon/zola-theme-void themes/void
```

Select it in `config.toml` and declare the two taxonomies it lists. Declare both even if you do not use series.

```toml
theme = "void"

generate_feeds = true
feed_filenames = ["atom.xml"]

taxonomies = [
    { name = "tags" },
    { name = "series" },
]
```

The homepage lists the pages of `content/posts`, newest first. Create `content/posts/_index.md` with `sort_by = "date"` in its front matter.

## Write a note

Only the title is required. The rest adds a date, a description printed under the title, tags, a place in a series, notes to see also and numbered references.

```toml
+++
title = "On distributed memory"
date = 2026-11-30
updated = 2026-12-01
description = "A note on convergent replicated states."

[taxonomies]
tags = ["crdt", "memory"]
series = ["distributed systems"]

[extra]
series_order = 3
related = ["posts/locality.md"]

[[extra.references]]
id = "study"
title = "A comprehensive study of Convergent and Commutative Replicated Data Types"
url = "https://inria.hal.science/inria-00555588"

[[extra.references]]
id = "crdt"
title = "Conflict-free Replicated Data Types"
url = "https://inria.hal.science/inria-00609399"
+++
```

Cite a reference by its `id`. The theme numbers the references in the order of the front matter and turns each citation into a link to its source, so no number is written by hand.

```md
A commutative merge is one property of a state-based CRDT. [@study] [@crdt]
```

A note points to three kinds of things, each written its own way.

| To | Written | What happens |
| --- | --- | --- |
| Another note | `[text](@/posts/other.md)` | Zola fails the build when the note is missing, and the other note counts yours as near under *see also* |
| A page elsewhere | `[text](https://example.org)` | The link is marked with an arrow |
| A source | `[@id]`, with a reference in the front matter | A number in the text, and the source in the list under the note |

The list under *see also* is worked out by the theme, with nothing to write for it: up to five notes, nearest first. A note is near when it links to this one or shares its tags, a rare tag counting more than a common one. `related` is only for the notes you want there whatever the theme finds: they come first.

An image or a block of MathML alone in its paragraph is laid on a grid of dots.

```html
<math display="block"><msup><mi>e</mi><mrow><mi>i</mi><mi>π</mi></mrow></msup><mo>+</mo><mn>1</mn><mo>=</mo><mn>0</mn></math>
```

[The same thing, rendered](https://1eedaegon.github.io/zola-theme-void/posts/writing/) · [A note with references, nearby notes and math](https://github.com/1eedaegon/zola-theme-void/blob/main/content/posts/memory.md) · [The source of the demo](https://github.com/1eedaegon/zola-theme-void/tree/main/content)

## Configure

Set these in the `[extra]` section of your `config.toml`.

| Setting | Default | Use |
| --- | --- | --- |
| `posts_section` | `"posts/_index.md"` | The section listed on the homepage |
| `nav` | series, tags, about | Links of the header. Each has a `name` and a `url`, which is a path of the site or a full URL |
| `eyebrow` | `"notes"` | The small label above the title of the homepage |
| `author` | `""` | Author of the pages that do not set `authors`, in the structured data |
| `image` | `""` | Picture of link previews: a file of the site or a full URL. A page overrides it with `image` under `[extra]` in its front matter |

Colors, in a dark and a light set, the width of the column and the two dot patterns are custom properties at the top of [`static/void.css`](https://github.com/1eedaegon/zola-theme-void/blob/main/static/void.css). To change them, copy the file to `static/void.css` in your site.

## Verification

| Check | Scope |
| --- | --- |
| Build | The demo site of this repository, with Zola 0.23.6 and with the development branch of Zola. Both write the same files |
| Gallery | `generate_docs.py` of getzola/themes processes the theme without an error |
| Pages | Homepage, the Markdown and math notes, a series and the tag index in Chrome 158 at 1000 px. Homepage and tag index at 390 px |
| Dark and light | The switch of the header in Chrome 158, driven over the DevTools protocol: it follows the system, a click picks the other scheme and the choice survives a new page, and picking what the system asks for goes back to following it |
| Metadata | Every page of the demo has a description of its own and JSON-LD that parses, checked by a script on the built HTML. Rich result validators have not been run |

Other browsers and a screen reader have not been tried. Math is drawn by the browser from MathML with the math font of the system, so its look depends on the device. Zola does not convert LaTeX or Typst to MathML yet: write MathML, or produce it with another tool, as the [math note of the demo](https://1eedaegon.github.io/zola-theme-void/posts/math/) does.

## License

MIT.
