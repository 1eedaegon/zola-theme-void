+++
title = "테마 설정하기"
date = 2026-11-26
description = "헤더, 홈, 그리고 색."

[taxonomies]
tags = ["안내"]
series = ["void 쓰기"]

[extra]
series_order = 5
+++

테마의 설정은 `config.toml`의 `[extra]`에 씁니다. 아래가 기본값입니다.

```toml
[extra]
posts_section = "posts/_index.md"
nav = [
    { name = "series", url = "series" },
    { name = "tags", url = "tags" },
    { name = "about", url = "about" },
]
eyebrow = "notes"
author = ""
image = ""
home_limit = 0
toc = false
```

| 설정 | 쓰임 |
| --- | --- |
| `posts_section` | 홈에 나열할 섹션 |
| `nav` | 헤더의 링크. 사이트 안의 경로이거나 전체 주소. 다른 언어에서 쓸 이름은 그 언어의 코드로 줍니다: `ko = "태그"` |
| `eyebrow` | 홈의 제목 위에 놓이는 작은 글자 |
| `author` | `authors`를 쓰지 않은 노트의 저자 |
| `image` | 링크 미리보기의 그림. 사이트의 파일이거나 전체 주소 |
| `home_limit` | 홈이 노트를 몇 편까지 보여 주고 나머지를 섹션으로 넘길지. `0`이면 전부 |
| `toc` | 모든 노트를 목차로 시작할지 |

홈의 제목과 설명은 사이트의 `title`과 `description`입니다. 노트의 front matter에서 `[extra]`에
`image`를 쓰면 그 노트는 미리보기에 자신의 그림을 씁니다.

## 색

색과 크기는 `void.css`의 맨 위에 한 번 선언한 사용자 정의 속성입니다. 화면은 읽는 사람의
시스템에 따라 어둡거나 밝고, 헤더 끝의 원을 누르면 반대쪽으로 바뀌고 그 선택이 기억됩니다.
아래는 어두운 쪽의 색이고, 밝은 쪽의 색은 파일에서 그 뒤에 이어집니다.

```css
:root {
  --bg: #111;
  --fg: #d7d7d7;
  --ink: #f5f5f5;
  --muted: #a8a8a8;
  --accent: #b5cfbd;
  --width: 640px;
}
```

바꾸려면 `themes/void/static/void.css`를 사이트의 `static/void.css`로 복사해 고칩니다. Zola는
테마의 파일 대신 사이트의 파일을 내보냅니다.

Zola에 무엇을 더 시킬 수 있는지는 이어지는 두 노트에 있습니다. 코드에 색을 입히는 것부터 두 번째
언어까지입니다.
