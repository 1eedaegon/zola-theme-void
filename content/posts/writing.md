+++
title = "Write a note"
date = 2026-11-22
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

A date puts the note in the list of the homepage, under its year. A description is what search
engines and link previews show.

```toml
date = 2026-01-12
description = "A note on convergent replicated states."
```

## Drafts

A note with `draft = true` is left out of the site until you remove the line. `zola serve --drafts`
shows it while you write.

## References

List what the note cites in its front matter. The theme numbers the references in order and
prints them under the note.

```toml
[[extra.references]]
title = "A comprehensive study of Convergent and Commutative Replicated Data Types"
url = "https://inria.hal.science/inria-00555588"
```

Cite one from the text with an HTML link to its number.

```html
A commutative merge is one property of a state-based CRDT. <a href="#ref-1">[1]</a>
```

[On distributed memory](@/posts/memory.md) does exactly this. The link has to be HTML because
Zola checks the anchors of Markdown links against the content of the note, and the list of
references is drawn by the theme.

## Related notes

`related` lists other notes worth reading, as paths from the content directory. This note points
to one, below.

```toml
[extra]
related = ["posts/markdown/index.md"]
```

Grouping notes is the subject of [the next note](@/posts/structure.md).
