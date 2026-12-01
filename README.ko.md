# void

Markdown으로 쓴 노트를 점으로 그린 사이트로 발행하는 Zola 테마입니다. 화면은 읽는 사람의 시스템 설정에 따라 어둡거나 밝게 나오고, 헤더의 버튼으로 직접 고를 수도 있습니다. 그림과 수식 뒤에는 점 격자가 깔리고, 제목에서 날짜까지는 점선이 이어지고, 시리즈 안의 위치는 사각형 줄로 보입니다. 노트 끝의 참고문헌과 가까운 노트는 테마가 알아서 만듭니다. 페이지는 스크립트 파일과 웹폰트를 불러오지 않습니다. 스크립트는 화면 선택을 기억하는 인라인 몇 줄뿐입니다.

테마의 기본 언어는 영어이고, 한국어를 함께 지원합니다. 이 문서는 [영어 README](https://github.com/1eedaegon/zola-theme-void/blob/main/README.md)와 같은 내용입니다.

[데모](https://1eedaegon.github.io/zola-theme-void/ko/) · [스타터 템플릿](https://github.com/1eedaegon/zola-void-starter/blob/main/README.ko.md) · [설치](https://github.com/1eedaegon/zola-theme-void/blob/main/README.ko.md#설치) · [노트 쓰기](https://github.com/1eedaegon/zola-theme-void/blob/main/README.ko.md#노트-쓰기) · [설정](https://github.com/1eedaegon/zola-theme-void/blob/main/README.ko.md#설정) · [더 켜기](https://github.com/1eedaegon/zola-theme-void/blob/main/README.ko.md#더-켜기) · [한국어 사이트](https://github.com/1eedaegon/zola-theme-void/blob/main/README.ko.md#한국어-사이트) · [English](https://github.com/1eedaegon/zola-theme-void/blob/main/README.md)

![void 테마의 홈 화면](screenshot.png)

## 설치

새 사이트를 시작한다면 [스타터](https://github.com/1eedaegon/zola-void-starter/blob/main/README.ko.md)로 저장소를 만드는 것이 가장 빠릅니다. 테마와 예시 노트 두 편, GitHub Pages에 발행하는 워크플로가 들어 있습니다.

Zola 0.23 이상으로 만든 사이트에 테마를 추가합니다.

```sh
git submodule add https://github.com/1eedaegon/zola-theme-void themes/void
```

`config.toml`에서 테마를 고르고, 테마가 보여 주는 taxonomy 두 개를 선언합니다. 시리즈를 쓰지 않더라도 둘 다 선언해야 합니다.

```toml
theme = "void"

generate_feeds = true
feed_filenames = ["atom.xml"]

taxonomies = [
    { name = "tags" },
    { name = "series" },
]
```

홈은 `content/posts`의 노트를 최신순으로 보여 줍니다. front matter에 `sort_by = "date"`를 쓴 `content/posts/_index.md`를 만듭니다.

## 노트 쓰기

필수는 제목뿐입니다. 나머지는 날짜, 제목 아래에 찍히는 설명, 태그, 시리즈 안의 자리, 함께 볼 노트를 더합니다.

```toml
+++
title = "분산 메모리에 대하여"
date = 2026-11-30
updated = 2026-12-01
description = "수렴하는 복제 상태에 관한 노트."

[taxonomies]
tags = ["crdt", "메모리"]
series = ["분산 시스템"]

[extra]
series_order = 3
related = ["posts/locality.md"]
+++
```

참고문헌은 front matter에 쓸 것이 없습니다. 출처는 사이트 밖으로 나가는 링크이고, 기대는 자리에 그대로 씁니다. 테마가 그 링크마다 뒤에 번호를 붙이고, 노트 아래에 나온 순서대로 모읍니다. 두 출처를 가르는 것은 주소라서, 같은 주소를 다시 링크하면 같은 번호가 붙습니다.

```md
교환법칙을 지키는 병합은 상태 기반 CRDT의 성질 가운데 하나이고, 이를
[종합한 연구](https://inria.hal.science/inria-00555588 "A comprehensive study of Convergent and Commutative Replicated Data Types")와
[이름을 붙인 논문](https://inria.hal.science/inria-00609399)이 보여 줍니다.
```

목록에서 출처의 이름은 링크의 제목이고, 제목이 없으면 링크의 글자입니다. front matter의 `[[extra.references]]`는 선택 사항입니다. 링크와 `url`이 같은 항목은 그 출처에 `title`을 주고, 그 밖의 항목은 본문이 링크하지 않은 출처로서 목록 끝에 놓입니다.

| 가리키는 것 | 쓰는 법 | 결과 |
| --- | --- | --- |
| 다른 노트 | `[글](@/posts/other.md)` | 그 노트가 없으면 Zola가 빌드를 멈춥니다. 상대 노트는 *함께 보기*에서 이 노트를 가깝다고 셉니다 |
| 다른 곳의 페이지 | `[글](https://example.org)` | 링크 뒤에 번호가 붙고, 그 페이지가 노트 아래 참고문헌에 들어갑니다 |

*함께 보기*는 테마가 계산하므로 쓸 것이 없습니다. 가까운 순으로 최대 다섯 편입니다. 이 노트를 링크한 노트와 태그가 겹치는 노트가 가까운 노트이고, 흔한 태그보다 드문 태그가 겹칠 때 더 가깝다고 봅니다. `related`는 테마가 무엇을 찾든 넣고 싶은 노트에만 쓰고, 그 노트들이 맨 앞에 옵니다.

문단에 홀로 놓인 그림이나 MathML 블록은 점 격자 위에 놓입니다.

```html
<math display="block"><msup><mi>e</mi><mrow><mi>i</mi><mi>π</mi></mrow></msup><mo>+</mo><mn>1</mn><mo>=</mo><mn>0</mn></math>
```

[같은 내용을 그린 화면](https://1eedaegon.github.io/zola-theme-void/ko/posts/writing/) · [참고문헌과 수식이 있는 노트](https://github.com/1eedaegon/zola-theme-void/blob/main/content/posts/memory.ko.md) · [데모의 원본](https://github.com/1eedaegon/zola-theme-void/tree/main/content)

## 설정

`config.toml`의 `[extra]`에 씁니다.

| 설정 | 기본값 | 쓰임 |
| --- | --- | --- |
| `posts_section` | `"posts/_index.md"` | 홈에 나열할 섹션 |
| `nav` | series, tags, about | 헤더의 링크. 항목마다 `name`과 `url`이 있고, `url`은 사이트 안의 경로이거나 전체 주소입니다. 다른 언어에서 쓸 이름은 그 언어의 코드로 줍니다: `ko = "태그"` |
| `eyebrow` | `"notes"` | 홈의 제목 위에 놓이는 작은 글자 |
| `author` | `""` | `authors`를 쓰지 않은 페이지의 저자. 비워 두면 `name.github.io`로 서비스되는 사이트에서는 `name`이 됩니다 |
| `author_url` | `""` | 저자의 프로필 주소. 비워 두면 그런 사이트에서는 `https://github.com/name`이 됩니다 |
| `image` | `""` | 링크 미리보기의 그림. 사이트의 파일이거나 전체 주소입니다. 비워 두면 테마의 기본 그림을 씁니다. 페이지는 front matter의 `[extra]`에 `image`를 써서 바꿉니다 |
| `google_site_verification`, `naver_site_verification` | `""` | Google Search Console과 네이버 서치어드바이저가 사이트 소유를 확인하려고 주는 코드 |
| `search_page` | `""` | 검색 페이지의 경로(`"search.md"`). 쓰면 홈의 목록 위에 검색창이 생기고, 입력한 낱말을 그 페이지로 넘깁니다 |
| `home_limit` | `0` | 홈이 노트를 몇 편까지 보여 주고 나머지를 섹션으로 넘길지. `0`이면 전부 보여 줍니다 |
| `toc` | `false` | 모든 노트를 목차로 시작할지. 노트 하나만 원하면 그 노트의 `[extra]`에 `toc = true`를 씁니다 |

색(어두운 쪽과 밝은 쪽 두 벌), 본문의 너비, 두 가지 점 무늬는 [`static/void.css`](https://github.com/1eedaegon/zola-theme-void/blob/main/static/void.css) 맨 위의 사용자 정의 속성입니다. 바꾸려면 그 파일을 사이트의 `static/void.css`로 복사해 고칩니다.

## 검색엔진

따로 설정할 것이 없습니다. 검색엔진과 답변 엔진이 읽는 정보를, 사이트에 이미 있는 내용에서 테마가 만들어 넣습니다.

| 무엇을 | 어디서 가져오는지 |
| --- | --- |
| 제목, 페이지마다 다른 설명, 대표 주소 | front matter. 설명이 없으면 본문 앞부분 |
| 저자와 저자의 프로필 | `author`와 `author_url`. 없으면 `name.github.io` 사이트의 GitHub 계정 |
| 링크 미리보기 그림 | `image`. 없으면 테마의 기본 그림 |
| 구조화 데이터 | 노트에는 날짜, 태그, 분량, 시리즈와 순번, 출처가 들어갑니다. 홈에는 사이트 검색 방법이, 모든 페이지에는 홈에서부터의 경로가 들어갑니다 |
| sitemap | 테마가 만듭니다. 쪽 번호가 붙은 목록 페이지와 검색 페이지는 뺍니다. 검색 페이지에는 색인하지 말라는 표시도 넣습니다 |
| 다른 언어의 같은 페이지 | Zola가 아는 번역 관계 |

직접 해야 하는 것은 두 가지입니다. 검색엔진에 사이트를 등록하는 일(위의 확인 코드 설정 두 개가 그 용도입니다)과 노트의 내용입니다.

## 더 켜기

아래는 Zola의 기능입니다. 사이트의 설정이 켜기 전에는 꺼져 있고, 켜면 테마가 모두 그립니다.

| 하고 싶은 것 | `config.toml`에 쓸 것 |
| --- | --- |
| 두 화면 모두에서 색을 입힌 코드 | `[markdown.highlighting]` 아래 `light_theme`과 `dark_theme` |
| `> [!NOTE]`로 쓰는 알림 상자 | `[markdown]` 아래 `github_alerts = true` |
| 용어와 뜻의 목록 | `[markdown]` 아래 `definition_list = true` |
| 제목마다 자신을 가리키는 링크 | `[markdown]` 아래 `insert_anchor_links = "right"` |
| 섹션, 태그, 시리즈의 목록을 쪽으로 나누기 | 섹션의 `_index.md`에, 또는 taxonomy에 `paginate_by` |
| 태그마다의 피드 | taxonomy에 `feed = true` |
| 노트를 검색하는 페이지 | `build_search_index = true`, `[search]` 아래 `index_format = "fuse_json"`, 그리고 `template = "search.html"`인 페이지 |
| 두 번째 언어 | taxonomy를 갖춘 `[languages.ko]`, 그리고 `note.ko.md` 같은 이름의 파일 |

[코드, 알림 상자, 목차](https://1eedaegon.github.io/zola-theme-void/ko/posts/blocks/) · [Zola 사용법 시리즈](https://1eedaegon.github.io/zola-theme-void/ko/series/zola-sseugi/) · [언어, 쪽 나누기, 검색](https://1eedaegon.github.io/zola-theme-void/ko/posts/site/) · [데모의 설정 파일](https://github.com/1eedaegon/zola-theme-void/blob/main/config.toml)

## 한국어 사이트

한국어로만 쓰는 사이트는 기본 언어를 바꾸면 됩니다. 테마가 찍는 말(참고문헌, 함께 보기, 목차, 수정, 알림 상자의 이름 등)이 한국어로 나옵니다.

```toml
default_language = "ko"

[extra]
eyebrow = "노트"
nav = [
    { name = "시리즈", url = "series" },
    { name = "태그", url = "tags" },
    { name = "소개", url = "about" },
]
```

영어와 한국어를 함께 쓰는 사이트는 영어를 기본으로 두고 한국어를 더합니다.

```toml
default_language = "en"

[languages.ko]
title = "void"
description = "점으로 그린 노트용 Zola 테마."
generate_feeds = true
build_search_index = true
taxonomies = [
    { name = "tags" },
    { name = "series" },
]

[extra]
nav = [
    { name = "series", url = "series", ko = "시리즈" },
    { name = "tags", url = "tags", ko = "태그" },
    { name = "about", url = "about", ko = "소개" },
]
```

- taxonomy의 이름은 언어와 상관없이 `tags`와 `series`로 선언합니다. 화면에는 `태그`, `시리즈`로 나옵니다.
- 한국어 노트는 원본 옆에 `writing.ko.md`처럼 둡니다. 노트의 섹션에도 `_index.ko.md`가 있어야 합니다.
- 한국어 페이지는 `/ko/` 아래에 놓입니다. 헤더는 페이지를 그 번역과 잇고, 검색엔진에는 어느 페이지가 어느 언어인지 알립니다.
- 한국어 노트 안의 내부 링크는 한국어 파일을 가리켜야 합니다: `[글](@/posts/other.ko.md)`.
- 색인을 켜면 태그 페이지와 시리즈 페이지에서도 그 안의 노트를 검색할 수 있고, 태그·시리즈 전체 목록은 입력하는 대로 좁혀집니다. 색인은 검색창에 처음 들어갈 때 한 번만 내려받고, 노트가 많아지면 `[search]`의 `truncate_content_length`로 줄일 수 있습니다.
- 검색은 입력한 낱말이 다른 낱말의 일부여도 찾으므로 조사가 붙은 명사도 찾습니다. `복제본`으로 찾으면 `복제본은`, `복제본이`가 있는 노트가 나옵니다. 한국어 색인을 쓰려면 `[languages.ko]` 아래에 `build_search_index = true`를 쓰고 `content/search.ko.md`를 만듭니다.

데모의 한국어 쪽이 이 구성으로 만든 예시입니다: [화면](https://1eedaegon.github.io/zola-theme-void/ko/) · [원본 파일](https://github.com/1eedaegon/zola-theme-void/tree/main/content/posts)

## 검증 범위

| 확인한 것 | 범위 |
| --- | --- |
| 빌드 | 이 저장소의 데모 사이트(영어와 한국어)를 Zola 0.23.6과 Zola 개발 브랜치로 빌드했습니다. 두 결과의 파일이 같습니다 |
| 갤러리 | getzola/themes의 `generate_docs.py`가 오류 없이 테마를 처리합니다 |
| 화면 | 코드·알림 상자·목차가 있는 노트의 두 화면, 한국어 홈과 한국어 노트, 쪽으로 나뉜 태그를 Chrome 158, 820px 너비에서 봤습니다 |
| 화면 전환 | Chrome 158을 DevTools 프로토콜로 조작해 확인했습니다. 시스템을 따르고, 누르면 반대 화면이 되고, 선택이 다음 페이지에서도 유지되고, 시스템과 같은 쪽을 고르면 다시 시스템을 따르고, 코드의 색도 함께 바뀝니다 |
| 검색 | 같은 방법으로 확인했습니다. 영어 낱말 둘로 둘 다 든 노트를 찾고, 한국어 명사를 조사가 붙은 채로 찾고, 어디에도 없는 낱말에는 없다고 알립니다 |
| 메타데이터 | 데모의 모든 페이지에 고유한 설명이 있고 JSON-LD가 파싱되는지, 빌드된 HTML을 스크립트로 검사했습니다. 리치 결과 검사기는 돌리지 않았습니다 |

다른 브라우저, 휴대전화, 스크린 리더로는 확인하지 않았습니다. 수식은 브라우저가 시스템의 수식 글꼴로 MathML을 그리므로 기기에 따라 모양이 다릅니다. Zola는 아직 LaTeX이나 Typst를 MathML로 바꿔 주지 않습니다. MathML을 직접 쓰거나 다른 도구로 만들어야 합니다.

## 라이선스

MIT.
