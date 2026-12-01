# void

Markdown으로 쓴 노트를 점으로 그린 사이트로 발행하는 Zola 테마입니다. 읽는 사람의 시스템 설정에 따라 어두운 화면과 밝은 화면이 자동으로 바뀌고, 헤더의 버튼으로 직접 고를 수도 있습니다. 그림과 수식 뒤에는 도트 그리드가 깔리고, 제목과 날짜 사이는 점선으로 잇고, 시리즈에서의 위치는 사각형 줄로 보여 줍니다. 페이지는 스크립트 파일과 웹폰트를 불러오지 않습니다. 스크립트는 다크·라이트 선택을 기억하는 인라인 몇 줄뿐입니다.

- **설치** — Zola 0.23 이상에서 `git submodule add https://github.com/1eedaegon/zola-theme-void themes/void`로 추가하고 `config.toml`에 `theme = "void"`와 `tags`, `series` 두 taxonomy를 선언합니다. 홈은 `content/posts`의 글을 최신순으로 보여 줍니다. [설치](README.md#install)
- **글쓰기** — front matter에 제목만 있으면 됩니다. 설명(`description`), 수정일(`updated`), 태그, 시리즈와 `series_order`, `related`, `references`는 필요할 때 더합니다. 출처는 본문에 바깥 링크로 쓰기만 하면 됩니다. 테마가 링크 뒤에 번호를 붙이고 노트 아래 references에 순서대로 모으며, 같은 주소는 같은 번호를 받습니다. front matter의 `references`는 선택 사항으로, 같은 `url`의 출처에 제목을 붙이거나 본문에 링크하지 않은 출처를 더할 때만 씁니다. 다른 노트는 `[글](@/posts/other.md)`로 씁니다. 노트 아래 *see also*는 테마가 자동으로 계산합니다. 이 노트를 링크한 노트와 태그가 겹치는 노트 중 가까운 순으로 최대 다섯 개이고, `related`로 고른 노트가 있으면 맨 앞에 옵니다. [노트 작성](README.md#write-a-note) · [예제 노트](content/posts/memory.md)
- **설정** — 홈에 보일 섹션, 헤더 링크, 홈의 라벨, 기본 저자, 링크 미리보기 이미지(`image`)를 `[extra]`에서 바꿉니다. 색(다크·라이트 두 벌)과 도트 패턴은 `static/void.css` 맨 위의 사용자 정의 속성입니다. [설정](README.md#configure) · [검증 범위](README.md#verification)
