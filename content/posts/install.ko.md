+++
title = "void 설치하기"
date = 2026-11-21
description = "Zola 사이트에 테마를 더하고 taxonomy 두 개를 선언합니다."

[taxonomies]
tags = ["안내"]
series = ["void 쓰기"]

[extra]
series_order = 1
+++

void는 Zola 0.23 이상에서 동작합니다. 사이트에 submodule로 추가합니다.

```sh
git submodule add https://github.com/1eedaegon/zola-theme-void themes/void
```

`config.toml`에서 테마를 고르고, 피드를 켜고, 테마가 보여 줄 taxonomy를 선언합니다. 시리즈를 쓸
계획이 없어도 둘 다 선언해야 합니다.

```toml
theme = "void"

generate_feeds = true
feed_filenames = ["atom.xml"]

taxonomies = [
    { name = "tags" },
    { name = "series" },
]
```

홈은 섹션 하나를 최신 노트부터 보여 줍니다. 그 섹션을 `content/posts/_index.md`로 만듭니다.

```toml
+++
title = "notes"
sort_by = "date"
+++
```

테마가 요구하는 것은 여기까지입니다. 다음 노트에서 [노트에 무엇을 쓰는지](@/posts/writing.ko.md)
봅니다.
