+++
title = "Markdown이 어떻게 보이는지"
date = 2026-11-24
description = "노트에 담을 수 있는 모든 요소를 테마가 그리는 그대로."

[taxonomies]
tags = ["안내", "markdown"]
series = ["void 쓰기"]

[extra]
series_order = 4
+++

본문은 시스템의 산세리프 글꼴로, 그 둘레의 모든 것은 고정폭 글꼴로 짭니다. 문단에는 **굵은** 말과
*강조한* 말, `인라인 코드`, [링크](https://www.getzola.org)와 각주를 담을 수 있습니다.[^fonts]

## 목록

- 목록의 항목
- 또 하나의 항목. 둘째 줄로 넘어갈 만큼 길게 써서, 표시 아래에서 글이 얼마나 들여 쓰이는지 볼 수
  있게 한 항목
  - 안쪽 항목
  - 그 옆의 항목

1. 순서가 있는 항목
2. 두 번째
3. 세 번째

## 인용

> 문제는 복제본이 갈라지느냐가 아니라, 언제든 다시 하나로 모일 수 있느냐다.

## 코드

```rust
/// 늘어나기만 하는 두 카운터를 합친다.
fn merge(a: u64, b: u64) -> u64 {
    a.max(b)
}
```

## 표

| 성질 | 뜻 |
| --- | --- |
| 교환법칙 | 두 병합의 순서가 결과를 바꾸지 않는다 |
| 결합법칙 | 병합을 묶는 방식이 결과를 바꾸지 않는다 |
| 멱등성 | 같은 상태를 두 번 병합해도 달라지지 않는다 |

## 그림

문단에 홀로 놓인 그림은 두 모서리 표시 사이의 점 격자 위에 놓입니다.

![세 복제본이 같아질 때까지 상태를 주고받는 모습](replicas.svg)

홀로 놓인 수식도 같은 자리를 얻습니다.

<math display="block"><mrow><mrow><mspace/><mi>Attention</mi></mrow><mo>&ApplyFunction;</mo><mrow><mo stretchy="false">(</mo><mi>Q</mi><mo>,</mo><mi>K</mi><mo>,</mo><mi>V</mi><mo stretchy="false">)</mo></mrow></mrow><mo>=</mo><mrow><mrow><mspace/><mi>softmax</mi></mrow><mo lspace="0.1667em">&ApplyFunction;</mo><mrow><mo>(</mo><mfrac><mrow><mi>Q</mi><msup><mi>K</mi><mi>T</mi></msup></mrow><msqrt><msub><mi>d</mi><mi>k</mi></msub></msqrt></mfrac><mo rspace="0.1667em">)</mo></mrow></mrow><mi>V</mi></math>

## 가로줄

가로줄은 점으로 된 선입니다.

---

## 제목

### 세 번째 단계의 제목

제목은 네 번째 단계까지 내려갑니다. 그보다 깊어지면 노트 하나가 아니라 둘일 가능성이 큽니다.

#### 네 번째 단계의 제목

[^fonts]: 글꼴은 내려받지 않습니다. 테마는 `system-ui`와 `ui-monospace`를 씁니다.
