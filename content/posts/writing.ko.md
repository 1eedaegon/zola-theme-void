+++
title = "노트 쓰기"
date = 2026-11-22
updated = 2026-12-01
description = "제목 하나뿐인 front matter에서 참고문헌까지."

[taxonomies]
tags = ["안내", "markdown"]
series = ["void 쓰기"]

[extra]
series_order = 2
related = ["posts/markdown/index.ko.md"]
+++

노트는 `content/posts`에 있는 Markdown 파일입니다. front matter에는 제목만 있으면 됩니다.

```toml
+++
title = "분산 메모리에 대하여"
+++
```

날짜를 쓰면 홈의 목록에서 그 해 아래에 놓이고, `updated`를 쓰면 마지막으로 고친 날이 옆에
나옵니다. 설명은 제목 아래에 찍히고, 검색엔진과 링크 미리보기에도 쓰입니다. 설명이 없는 노트는
본문의 첫 부분으로 대신합니다.

```toml
date = 2026-01-12
updated = 2026-02-03
description = "수렴하는 복제 상태에 관한 노트."
```

## 초안

`draft = true`인 노트는 그 줄을 지울 때까지 사이트에서 빠집니다. 쓰는 동안에는
`zola serve --drafts`로 볼 수 있습니다.

## 참고문헌

출처는 링크입니다. 기대는 자리에 그대로 씁니다. 사이트 밖으로 나가는 여느 링크와 같습니다.

```md
교환법칙을 지키는 병합은 상태 기반 CRDT의 성질 가운데 하나이고, 이를
[종합한 연구](https://inria.hal.science/inria-00555588)와
[이름을 붙인 논문](https://inria.hal.science/inria-00609399)이 보여 줍니다.
```

쓸 것은 이게 전부입니다. 테마가 링크마다 뒤에 번호를 붙이고, 노트 아래에 나온 순서대로
모읍니다. 여기서는 `[1]`과 `[2]`입니다. 두 출처를 가르는 것은 주소이므로, 첫 번째를 나중에 다시
링크하면 다시 `[1]`이 됩니다. 손으로 매기는 번호가 없으니 글을 옮겨도 맞출 것이 없습니다.

목록에서 출처의 이름은 링크의 글자입니다. 글자가 이름으로 알맞지 않으면 링크에 제목을 줍니다.

```md
[종합한 연구](https://inria.hal.science/inria-00555588 "A comprehensive study of
Convergent and Commutative Replicated Data Types")
```

front matter는 본문으로 말할 수 없는 것에만 씁니다. 링크와 주소가 같은 항목은 그 출처의 이름이
됩니다. 긴 제목을 문장 밖에 두고 싶을 때 씁니다. 주소가 다르거나 없는 항목은 본문이 링크하지
않은 출처이고, 목록의 끝에 놓입니다.

```toml
[[extra.references]]
title = "Shapiro 외, Conflict-free Replicated Data Types (2011)"
url = "https://inria.hal.science/inria-00609399"

[[extra.references]]
title = "웹에 없는 책"
```

[분산 메모리에 대하여](@/posts/memory.ko.md)는 출처 둘을 쓰고, 그중 하나를 두 번 인용합니다.

## 노트로 가는 링크, 밖으로 가는 링크

| 가리키는 것 | 쓰는 법 | 결과 |
| --- | --- | --- |
| 다른 노트 | `[글](@/posts/other.ko.md)` | 그 노트가 없으면 Zola가 빌드를 멈춥니다. 상대 노트는 *함께 보기*에서 이 노트를 가깝다고 셉니다 |
| 다른 곳의 페이지 | `[글](https://example.org)` | 링크 뒤에 번호가 붙고, 그 페이지가 노트 아래 참고문헌에 들어갑니다 |

`@/` 뒤의 경로는 content 디렉터리에서 시작합니다. Zola가 페이지를 잇는 방식이 이것이고, Zola가
검사할 수 있는 것도 이것뿐입니다. 사이트의 노트는 주소가 아니라 이 형식으로 링크하세요. 주소로
쓰면 테마가 출처로 여깁니다.

## 함께 보기

노트 끝의 *함께 보기*는 테마가 계산합니다. 쓸 것이 없습니다. 이 노트를 링크한 노트와 태그가
겹치는 노트를 모아 가까운 것부터 놓습니다. 가까움을 어떻게 재는지는 다음 노트에 있습니다.

`related`는 테마가 무엇을 찾든 그 자리에 두고 싶은 노트를 위한 것입니다. content 디렉터리에서
시작하는 경로로 쓰고, 맨 앞에 놓이며, 다섯 자리 가운데 남은 자리를 테마가 채웁니다. 이 노트는
하나를 골랐습니다.

```toml
[extra]
related = ["posts/markdown/index.ko.md"]
```

노트를 묶는 방법은 [다음 노트](@/posts/structure.ko.md)에서 다룹니다.
