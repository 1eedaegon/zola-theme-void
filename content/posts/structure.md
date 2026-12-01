+++
title = "Series, tags and backlinks"
date = 2026-11-23
description = "Three ways a note is tied to the others."

[taxonomies]
tags = ["guide"]
series = ["using void"]

[extra]
series_order = 3
+++

A list of titles says little about how notes relate. void shows three relations, and asks you to
maintain only two of them.

## Series

A series is an ordered run of notes. Name it in the taxonomies of each note and give the note
its place.

```toml
[taxonomies]
series = ["using void"]

[extra]
series_order = 3
```

The name of the series sits above the title with one square per note, the current one lit.
Under the note, the whole series is listed on a dotted line, with links to the previous and the
next note. You are reading the third of six.

A note belongs to one series at most. The `series` link of the header lists them all.

## Tags

Tags cut across series. [Locality and coordination](@/posts/locality.md) and
[On distributed memory](@/posts/memory.md) are in the same series, but only the second is
tagged `memory`.

```toml
[taxonomies]
tags = ["crdt", "memory", "distributed"]
```

## Backlinks

Backlinks are the relation you do not maintain. When a note links to another one with an
internal link, Zola records it, and the theme lists it under the note that was linked.

```md
Replicas that accept writes [on their own](@/posts/locality.md) diverge.
```

That line is in [The nature of convergence](@/posts/convergence.md), so the note on locality
lists it. This note links to four others, and each of them now names it under its backlinks.
The fourth is [What Markdown looks like](@/posts/markdown/index.md), which comes next.
