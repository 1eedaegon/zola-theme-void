# void

Markdown으로 쓴 노트를 점으로 그린 어두운 사이트로 발행하는 Zola 테마입니다. 그림과 수식 뒤에는 도트 그리드가 깔리고, 제목과 날짜 사이는 점선으로 잇고, 시리즈에서의 위치는 사각형 줄로 보여 줍니다. 페이지는 스크립트와 웹폰트를 불러오지 않습니다.

- **설치** — Zola 0.23 이상에서 `git submodule add https://github.com/1eedaegon/zola-theme-void themes/void`로 추가하고 `config.toml`에 `theme = "void"`와 `tags`, `series` 두 taxonomy를 선언합니다. 홈은 `content/posts`의 글을 최신순으로 보여 줍니다. [설치](README.md#install)
- **글쓰기** — front matter에 제목만 있으면 됩니다. 태그, 시리즈와 `series_order`, `related`, `references`는 필요할 때 더합니다. `[글](@/posts/other.md)`로 다른 노트를 링크하면 상대 노트에 백링크가 생깁니다. [노트 작성](README.md#write-a-note) · [예제 노트](content/posts/memory.md)
- **설정** — 홈에 보일 섹션, 헤더 링크, 홈의 라벨, 기본 저자를 `[extra]`에서 바꿉니다. 색과 도트 패턴은 `static/void.css` 맨 위의 사용자 정의 속성입니다. [설정](README.md#configure) · [검증 범위](README.md#verification)
