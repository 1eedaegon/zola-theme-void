+++
title = "Write a note"
date = 2026-11-22
updated = 2026-12-01
description = "The front matter of a note, from a bare title to its references."

[taxonomies]
tags = ["guide", "markdown"]
series = ["using void"]

[extra]
series_order = 2
related = ["posts/markdown/index.md"]
+++

A note is a Markdown file in `content/posts`. Its front matter needs a title and nothing else.

```toml
+++
title = "On distributed memory"
+++
```

A date puts the note in the list of the homepage, under its year, and `updated` adds the day it
last changed next to it. A description is printed under the title, and is what search engines
and link previews show. A note without one is described by its first words.

```toml
date = 2026-01-12
updated = 2026-02-03
description = "A note on convergent replicated states."
```

## Drafts

A note with `draft = true` is left out of the site until you remove the line. `zola serve --drafts`
shows it while you write.

## References

List what the note cites in its front matter, one block for each source, and give each an `id`.

```toml
[[extra.references]]
id = "study"
title = "A comprehensive study of Convergent and Commutative Replicated Data Types"
url = "https://inria.hal.science/inria-00555588"

[[extra.references]]
id = "crdt"
title = "Conflict-free Replicated Data Types"
url = "https://inria.hal.science/inria-00609399"
```

Cite a source from the text by its `id`. Two sources for one claim are two citations side by
side, and a source can be cited as often as needed.

```md
A commutative merge is one property of a state-based CRDT. [@study] [@crdt]
```

You never write a number. The theme prints the sources under the note in the order of the front
matter, numbers them, and turns each citation into a link to its source: here `[1] [2]`. Move a
block, or add one in the middle, and every number of the note follows.
[On distributed memory](@/posts/memory.md) does exactly this.

## Three kinds of links

A note points to three kinds of things, and each is written its own way.

| to | written | what happens |
| --- | --- | --- |
| another note | `[text](@/posts/other.md)` | Zola fails the build when the note is missing, and the other note counts yours as near under *see also* |
| a page elsewhere | `[text](https://example.org)` | the link is marked with an arrow, [like this one](https://www.getzola.org/documentation/content/linking/) |
| a source | `[@id]`, with a reference in the front matter | a number in the text, and the source in the list under the note |

The path after `@/` starts at the content directory. That form is how Zola itself links pages,
and the only one it can check: use it for every note of the site rather than its address. A link
to read more goes in the text. Something the note relies on goes in the references.

## See also

The list under *see also*, at the end of a note, is worked out by the theme: there is nothing to
write for it. It takes the notes that link to this one and the notes that share its tags, and
puts the nearest first. The next note tells how near is measured.

`related` is for the notes you want there whatever the theme finds. They are paths from the
content directory, they come first, and the theme fills what is left of the five places. This
note picks one.

```toml
[extra]
related = ["posts/markdown/index.md"]
```

Grouping notes is the subject of [the next note](@/posts/structure.md).
