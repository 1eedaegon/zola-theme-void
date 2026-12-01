+++
title = "코드, 알림 상자, 목차"
date = 2026-11-27
description = "Zola의 스위치 몇 개를 켜면 노트에 담을 수 있는 것들."

[taxonomies]
tags = ["안내", "markdown"]
series = ["void 쓰기"]

[extra]
series_order = 6
toc = true
+++

Zola는 기본값보다 더 많은 것을 Markdown으로 할 수 있습니다. 아래의 블록은 모두 `config.toml`의 한
줄로 켜지고, 테마가 전부 그립니다. 이 노트가 목차로 시작하는 것은 front matter가 그렇게 청했기
때문입니다.

## 색을 입힌 코드

밝은 화면과 어두운 화면에 쓸 테마를 하나씩 정합니다. 코드는 페이지를 따릅니다. 읽는 사람의
시스템을, 또는 헤더의 전환 버튼을 따릅니다.

```toml
[markdown.highlighting]
light_theme = "github-light"
dark_theme = "github-dark"
```

```rust
/// 늘어나기만 하는 카운터. 복제본마다 칸이 하나씩 있다.
#[derive(Clone, Default)]
struct GCounter {
    slots: Vec<u64>,
}

impl GCounter {
    fn merge(&mut self, other: &GCounter) {
        for (mine, theirs) in self.slots.iter_mut().zip(&other.slots) {
            *mine = (*mine).max(*theirs);
        }
    }
}
```

블록에 `linenos`를 쓰면 줄 번호가 붙습니다.

```python,linenos
def value(slots: list[int]) -> int:
    """모든 복제본이 본 것을 더한 값이 카운트다."""
    return sum(slots)
```

## 알림 상자

알림 상자는 종류로 시작하는 인용입니다.

```toml
[markdown]
github_alerts = true
```

```md
> [!NOTE]
> 복제본은 서로 같아지기 전에 답할 수 있습니다.
```

> [!NOTE]
> 복제본은 서로 같아지기 전에 답할 수 있습니다.

> [!TIP]
> 병합이 교환법칙을 지키면 전달되는 순서는 문제가 되지 않습니다.

> [!IMPORTANT]
> 한 번 병합한 상태는 되돌리지 않습니다.

> [!WARNING]
> 시계는 카운터가 아닙니다. 두 복제본이 같은 시각을 읽을 수 있습니다.

> [!CAUTION]
> 카운터의 칸을 지우면 그 복제본이 센 것이 사라집니다.

## 용어

한 줄에 용어를 쓰고, 다음 줄에 쌍점과 뜻을 씁니다.

```toml
[markdown]
definition_list = true
```

복제본
: 혼자서도 쓰기를 받는, 상태의 사본.

병합
: 두 복제본이 만났을 때 서로의 상태에 하는 일.

## 목차

front matter의 `[extra]`에 `toc = true`를 쓰면 노트의 제목들이 맨 위에 접힌 채로 나옵니다. 모든
노트에 목차를 주려면 `config.toml`의 `[extra]`에 `toc = true`를 씁니다.

### 제목으로 가는 링크

`insert_anchor_links`를 켜면 제목마다 자신을 가리키는 링크가 붙습니다. 제목에 포인터를 올리면 뒤에
`#`으로 나타납니다.

```toml
[markdown]
insert_anchor_links = "right"
```

언어, 쪽으로 나눈 목록, 검색은 [마지막 노트](@/posts/site.ko.md)에서 다룹니다.
