# void

Write notes in Markdown and publish them as a site drawn with dots, dark or light as the reader's system asks, or as the reader picks with the switch of the header. A grid of dots sits behind a figure or an equation, a dotted line runs from a title to its date, and a row of squares shows where a note is in its series. Each note ends with its references and with the notes nearest to it, both worked out by the theme. Pages load no script file and no web font: the only script is a few inline lines that remember the dark or light choice.

[Demo](https://1eedaegon.github.io/zola-theme-void/) · [Starter template](https://github.com/1eedaegon/zola-void-starter) · [Install](https://github.com/1eedaegon/zola-theme-void#install) · [Write a note](https://github.com/1eedaegon/zola-theme-void#write-a-note) · [Configure](https://github.com/1eedaegon/zola-theme-void#configure) · [Turn on more](https://github.com/1eedaegon/zola-theme-void#turn-on-more) · [한국어](https://github.com/1eedaegon/zola-theme-void/blob/main/README.ko.md)

![The homepage of the void theme](screenshot.png)

## Install

To start a new site, make a repository from the [starter](https://github.com/1eedaegon/zola-void-starter): it has the theme, two sample notes and a workflow that publishes on GitHub Pages.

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

Only the title is required. The rest adds a date, a description printed under the title, tags, a place in a series and notes to see also.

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
+++
```

References need nothing there. A source is a link that leaves the site, written where the note relies on it. The theme puts a number after each of these links and lists them under the note, in the order they come. The address tells two sources apart: linking one again gives its number again.

```md
A commutative merge is one property of a state-based CRDT, as the
[comprehensive study](https://inria.hal.science/inria-00555588 "A comprehensive study of Convergent and Commutative Replicated Data Types")
of them and the [paper that named them](https://inria.hal.science/inria-00609399) show.
```

In the list, a source goes by the title of its link, or by its text. `[[extra.references]]` in the front matter is optional: an entry with the `url` of a link gives that source its `title`, and any other entry is a source the text does not link, listed after the others.

| To | Written | What happens |
| --- | --- | --- |
| Another note | `[text](@/posts/other.md)` | Zola fails the build when the note is missing, and the other note counts yours as near under *see also* |
| A page elsewhere | `[text](https://example.org)` | A number after the link, and the page in the references under the note |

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
| `nav` | series, tags, about | Links of the header. Each has a `name` and a `url`, which is a path of the site or a full URL. A link takes its name in another language under the code of that language: `ko = "태그"` |
| `eyebrow` | `"notes"` | The small label above the title of the homepage |
| `author` | `""` | Author of the pages that do not set `authors`. Left empty on a site served at `name.github.io`, it is `name` |
| `author_url` | `""` | Where the author can be found. Left empty on such a site, it is `https://github.com/name` |
| `image` | `""` | Picture of link previews: a file of the site or a full URL. Left empty, it is a card of the theme. A page overrides it with `image` under `[extra]` in its front matter |
| `google_site_verification`, `naver_site_verification` | `""` | The codes Google Search Console and Naver Search Advisor give to prove the site is yours |
| `search_page` | `""` | The page that searches, as `"search.md"`. With it, the homepage asks for words above its list and hands them to that page |
| `home_limit` | `0` | How many notes the homepage lists before it sends to the section for the rest. `0` lists them all |
| `toc` | `false` | Whether every note opens with the list of its headings. A note asks for its own with `toc = true` under `[extra]` |

Colors, in a dark and a light set, the width of the column and the two dot patterns are custom properties at the top of [`static/void.css`](https://github.com/1eedaegon/zola-theme-void/blob/main/static/void.css). To change them, copy the file to `static/void.css` in your site.

## Search engines

Nothing has to be set for this. Each page gets what search and answer engines read, from what the site already says.

| What | Where it comes from |
| --- | --- |
| A title, a description of its own and a canonical address | The front matter, or the first words of the page |
| Who wrote it, with a profile | `author` and `author_url`, or the GitHub account of a `name.github.io` site |
| A picture for link previews | `image`, or the card of the theme |
| Structured data | A note says its dates, tags, length, series, place in it and sources. The homepage says how to search the site. Each page says its path from the homepage |
| A sitemap | Written by the theme: without the numbered pages of lists and without the search page, which is also marked not to be indexed |
| The same page in other languages | The translations Zola knows |

Two things remain yours: registering the site with the search engines, for which the two verification settings exist, and what the notes say.

## Turn on more

These are features of Zola. Each is off until the configuration of the site asks for it, and the theme draws them all.

| For | In `config.toml` |
| --- | --- |
| Code coloured in both schemes | `light_theme` and `dark_theme` under `[markdown.highlighting]` |
| Alerts, written `> [!NOTE]` | `github_alerts = true` under `[markdown]` |
| Lists of terms | `definition_list = true` under `[markdown]` |
| A link on each heading to itself | `insert_anchor_links = "right"` under `[markdown]` |
| The list of a section, of a tag or of a series, cut in pages | `paginate_by` in the `_index.md` of the section, or on the taxonomy |
| A feed for each tag | `feed = true` on the taxonomy |
| A page that searches the notes | `build_search_index = true`, `index_format = "fuse_json"` under `[search]`, and a page with `template = "search.html"` |
| A second language | `[languages.ko]` with its taxonomies, and files named `note.ko.md` |

The theme is written in English and also speaks Korean. In a language it does not know, its own words stay English. For a site in Korean only, `default_language = "ko"` is all it takes.

```toml
default_language = "en"

[languages.ko]
title = "void"
generate_feeds = true
build_search_index = true
taxonomies = [
    { name = "tags" },
    { name = "series" },
]
```

A note in the second language is a file beside the original, `writing.ko.md` beside `writing.md`, and the section needs its `_index.ko.md`. The header links each page to its translations, and search engines are told which page is in which language.

Search finds the notes that hold every word typed, anywhere in a word, which is what finds a Korean noun under its particle. With an index, the page of a tag or of a series also searches its own notes, and the lists of all tags and all series narrow as you type. The index is fetched once, when the reader first comes to a search field, and typing then makes no request. When the notes become many, `truncate_content_length` under `[search]` keeps the index small.

[Code, alerts and contents](https://1eedaegon.github.io/zola-theme-void/posts/blocks/) · [A series on Zola itself](https://1eedaegon.github.io/zola-theme-void/series/using-zola/) · [Languages, pages and search](https://1eedaegon.github.io/zola-theme-void/posts/site/) · [The configuration of the demo](https://github.com/1eedaegon/zola-theme-void/blob/main/config.toml) · [The demo in Korean](https://1eedaegon.github.io/zola-theme-void/ko/)

## Verification

| Check | Scope |
| --- | --- |
| Build | The demo site of this repository, in English and Korean, with Zola 0.23.6 and with the development branch of Zola. Both write the same files |
| Gallery | `generate_docs.py` of getzola/themes processes the theme without an error |
| Pages | A note with code, alerts and contents in both schemes, the Korean homepage and a Korean note, a tag cut in pages, in Chrome 158 at 820 px |
| Dark and light | The switch of the header in Chrome 158, driven over the DevTools protocol: it follows the system, a click picks the other scheme and the choice survives a new page, picking what the system asks for goes back to following it, and coloured code changes with it |
| Search | In the same way: two English words find the notes that hold both, a Korean noun is found under its particles, and a word that is nowhere says so |
| Metadata | Every page of the demo has a description of its own and JSON-LD that parses, checked by a script on the built HTML. Rich result validators have not been run |

Other browsers, a phone and a screen reader have not been tried. Math is drawn by the browser from MathML with the math font of the system, so its look depends on the device. Zola does not convert LaTeX or Typst to MathML yet: write MathML, or produce it with another tool, as the [math note of the demo](https://1eedaegon.github.io/zola-theme-void/posts/math/) does. A block of Typst code is coloured differently by the two versions of Zola, so the demo leaves its one such block plain.

## License

MIT.
