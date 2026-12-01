+++
title = "언어, 쪽 나누기, 검색"
date = 2026-11-29
description = "두 번째 언어, 쪽으로 나눈 목록, 태그마다의 피드, 그리고 검색하는 페이지."

[taxonomies]
tags = ["안내"]
series = ["void 쓰기"]

[extra]
series_order = 7
+++

사이트는 세 방향으로 자랍니다. 언어가 늘고, 노트가 늘고, 찾을 것이 늡니다. 셋 모두 Zola의
기능이고, 테마가 그것을 따릅니다.

## 두 번째 언어

테마는 영어로 쓰였고 한국어도 압니다. 이 사이트에는 둘 다 있습니다. 헤더의 `en`은
[이 노트의 영어판](@/posts/site.md)으로 이어집니다.

`config.toml`에 언어와 그 언어의 taxonomy를 선언합니다. taxonomy의 이름은 그대로 `tags`와
`series`입니다.

```toml
default_language = "en"

[languages.ko]
title = "void"
description = "점으로 그린 노트용 Zola 테마."
generate_feeds = true
taxonomies = [
    { name = "tags" },
    { name = "series" },
]
```

그 언어의 노트는 원본 옆에 놓인 파일이고, 확장자 앞에 언어 코드가 붙습니다. 노트의 섹션에도
그 언어의 파일이 있어야 합니다.

```
content/posts/_index.md        content/posts/_index.ko.md
content/posts/writing.md       content/posts/writing.ko.md
```

나머지는 테마가 합니다. 테마가 찍는 말은 페이지의 언어를 따르고, 헤더는 페이지를 그 번역과 잇고,
검색엔진에는 어느 페이지가 어느 언어인지 알립니다. 헤더의 링크는 언어 코드 아래에 그 언어의
이름을 가질 수 있습니다.

```toml
nav = [
    { name = "tags", url = "tags", ko = "태그" },
]
```

테마가 모르는 언어는 영어 낱말을 씁니다.

한국어만 쓰는 사이트라면 더 간단합니다. `default_language = "ko"` 한 줄이면 테마의 말이
한국어로 나옵니다.

## 쪽으로 나눈 목록

기본으로는 모든 목록이 한 쪽에 다 나옵니다. 섹션의 목록을 나누려면 `_index.md`에 크기를 줍니다.

```toml
+++
title = "노트"
sort_by = "date"
paginate_by = 6
+++
```

taxonomy의 목록은 taxonomy를 선언하는 곳에서 나눕니다. 이 사이트에서는 태그 하나가 노트를 다섯
편씩 보여 주고, `안내` 태그에는 그보다 많은 노트가 있습니다.

```toml
taxonomies = [
    { name = "tags", paginate_by = 5 },
]
```

홈은 자신의 섹션이 아닌 다른 섹션을 나열하므로 Zola가 나눌 수 없습니다. `config.toml`의
`[extra]`에 `home_limit`를 쓰면 홈은 최근 노트만 보여 주고, 나머지가 있는 섹션으로 가는 링크를
덧붙입니다.

## 태그마다의 피드

taxonomy에 `feed = true`를 쓰면 그 항목마다 피드가 생기고, 항목의 페이지 아래에 링크됩니다.

```toml
taxonomies = [
    { name = "tags", feed = true },
]
```

## 검색

Zola가 노트의 색인을 쓰고, 그것을 읽는 페이지는 테마의 템플릿입니다.

```toml
build_search_index = true

[search]
index_format = "fuse_json"
```

페이지를 `content/search.md`로 만들고 헤더에서 링크합니다.

```toml
+++
title = "검색"
template = "search.html"
+++
```

입력한 낱말이 모두 들어 있는 노트를 찾고, 낱말은 다른 낱말의 일부여도 됩니다. 그래서 조사가 붙은
명사도 찾습니다. `복제본`으로 찾으면 `복제본은`, `복제본이`가 있는 노트가 나옵니다. 색인과
스크립트는 그 페이지에서만 불러옵니다. [해 보세요](@/search.ko.md).

두 번째 언어에는 그 언어의 색인이 따로 있습니다. `[languages.ko]` 아래에
`build_search_index = true`를 쓰고 `content/search.ko.md`를 만듭니다.
