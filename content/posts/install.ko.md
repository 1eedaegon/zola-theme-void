+++
title = "void 설치하기"
date = 2026-11-21
description = "Zola 사이트에 테마를 추가하고 taxonomy 두 개를 선언합니다."

[taxonomies]
tags = ["안내"]
series = ["void 쓰기"]

[extra]
series_order = 1
+++

void를 쓰려면 Zola 0.23 이상이 필요합니다. 사이트에 submodule로 추가하세요.

```sh
git submodule add https://github.com/1eedaegon/zola-theme-void themes/void
```

`config.toml`에서 테마를 지정하고 피드를 켠 다음, taxonomy 두 개를 선언합니다. 시리즈를 쓰지
않더라도 둘 다 있어야 합니다.

```toml
theme = "void"

generate_feeds = true
feed_filenames = ["atom.xml"]

taxonomies = [
    { name = "tags" },
    { name = "series" },
]
```

홈에는 섹션 하나의 노트가 최신순으로 나옵니다. 이 섹션은 `content/posts/_index.md`로 만듭니다.

```toml
+++
title = "notes"
sort_by = "date"
+++
```

설치는 이게 전부입니다. 다음 노트에서는 [노트를 쓰는 방법](@/posts/writing.ko.md)을 다룹니다.
