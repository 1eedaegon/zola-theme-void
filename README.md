# void

A quiet dark theme for [Zola](https://www.getzola.org): the surface is empty, the structure is not.

A page shows a title, a date and text. Underneath, notes belong to series, carry tags, cite
references and list the notes that link to them. There is no script, no web font, no card, no
shadow and no animation.

![The void theme](screenshot.png)

## Features

- Series, ordered, with previous and next links
- Tags
- Backlinks, found by Zola from the links between your notes
- References and related notes, declared in the front matter
- Math as MathML: no script or stylesheet to load
- Canonical URL, Open Graph and JSON-LD metadata, Atom feed, sitemap, `robots.txt`
- Works without JavaScript, 2 kB of CSS once compressed

## Requirements

Zola 0.23 or later.

## Installation

```sh
cd your-site
git submodule add https://github.com/1eedaegon/zola-theme-void themes/void
```

Then in your `config.toml`:

```toml
theme = "void"

generate_feeds = true
feed_filenames = ["atom.xml"]

taxonomies = [
    { name = "tags" },
    { name = "series" },
]
```

Both taxonomies must be declared, even if you do not use series.

## Content

The homepage lists the pages of one section, `posts` by default, newest first:

```
content/
├── about.md
└── posts/
    ├── _index.md      # sort_by = "date"
    └── a-note.md
```

A note sets what it needs in its front matter. Everything but the title is optional:

```toml
+++
title = "On distributed memory"
date = 2026-11-30
description = "A note on convergent replicated states."

[taxonomies]
tags = ["crdt", "memory"]
series = ["distributed systems"]

[extra]
# The place of the note in its series
series_order = 3
# Other notes worth reading, as paths from the content directory
related = ["posts/locality.md"]

# Numbered in order: the first one is [1]
[[extra.references]]
title = "A comprehensive study of Convergent and Commutative Replicated Data Types"
url = "https://inria.hal.science/inria-00555588"
+++
```

To cite a reference from the text, link to its number with HTML. Zola checks the anchors of
Markdown links against the content, and the list of references is not part of it:

```html
A commutative merge is one property of a state-based CRDT. <a href="#ref-1">[1]</a>
```

Backlinks need nothing: when a note links to another with `[text](@/posts/other.md)`, the
other one lists it.

## Configuration

These are the defaults. Override them in the `[extra]` section of your `config.toml`:

```toml
[extra]
# The section listed on the homepage
posts_section = "posts/_index.md"
# Links of the header. A `url` is either a path of the site or a full URL.
nav = [
    { name = "series", url = "series" },
    { name = "tags", url = "tags" },
    { name = "about", url = "about" },
]
# Fallback author of the pages that do not set `authors`
author = ""
```

Colors and widths are CSS custom properties at the top of `static/void.css`. To change them
without editing the theme, copy the file to `static/void.css` in your site.

## Math

The theme styles MathML, which browsers draw themselves with the math font of the system.
Zola does not write MathML from LaTeX or Typst yet, so until it does, either write MathML by
hand or produce it with another tool:

```html
<math display="block"><msup><mi>e</mi><mrow><mi>i</mi><mi>π</mi></mrow></msup><mo>+</mo><mn>1</mn><mo>=</mo><mn>0</mn></math>
```

## License

MIT
