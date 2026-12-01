+++
title = "분산 메모리에 대하여"
date = 2026-01-12
description = "수렴하는 복제 상태에 관한 노트."

[taxonomies]
tags = ["crdt", "메모리"]

[[extra.references]]
title = "Shapiro 외, Conflict-free Replicated Data Types (2011)"
url = "https://inria.hal.science/inria-00609399"
+++

분산 메모리 시스템에 상태의 단 하나뿐인 권위 있는 표현이 꼭 필요한 것은 아닙니다.

복제본은 저마다 따로 변해 갑니다. 교환법칙을 지키는 병합은 상태 기반 CRDT의 성질 가운데
하나이고, 이를
[종합한 연구](https://inria.hal.science/inria-00555588 "A comprehensive study of Convergent and Commutative Replicated Data Types")와
[이름을 붙인 논문](https://inria.hal.science/inria-00609399)이 보여 줍니다.

<math display="block"><mrow><msub><mi>s</mi><mn>1</mn></msub><mo>⊔</mo><msub><mi>s</mi><mn>2</mn></msub><mo>=</mo><msub><mi>s</mi><mn>2</mn></msub><mo>⊔</mo><msub><mi>s</mi><mn>1</mn></msub></mrow></math>

병합이 반격자의 결합이 되려면 결합법칙과 멱등성도 필요합니다. 상태
<math><msub><mi>s</mi><mn>1</mn></msub></math>은 이미 본 것을 다시 받아도 달라지지 않고, 이것도
[같은 연구](https://inria.hal.science/inria-00555588)가 증명합니다.[^order]

[^order]: 그래서 전달되는 순서를 통제할 필요가 없습니다.
