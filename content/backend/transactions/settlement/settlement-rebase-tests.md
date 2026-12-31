---
aliases: ["obsidian/settlement-rebase-tests", "ddd/settlement-rebase-tests"]
publish: true
title: "정산 브랜치에서 기존 테스트를 어떻게 이어갈까요?"
description: "브랜치 통합 뒤 재고 테스트의 생성 API를 바꾸고 단언을 유지한 사례"
tags: ["Testing", "Java"]
---

브랜치를 통합하다 보면 테스트가 옛 패키지와 생성 메서드를 계속 가리킬 수 있습니다. 정산 실습 브랜치에서는 재고 테스트가 사용하던 `Product` import와 생성 호출을 새 도메인 클래스의 `Product.register(...)`에 맞췄습니다.

## 픽스처를 바꾸되 검사하는 규칙을 유지하기

재고 10개의 상품을 만드는 방식은 바뀌었지만 테스트가 검증하는 시나리오는 유지했습니다.

- 3개를 차감하면 재고가 7개가 되고, 7개를 더 차감하면 0개가 됩니다.
- 재고보다 많은 수량을 요청하면 예외가 발생하고 재고는 10개로 남습니다.
- 0과 음수도 예외가 발생하며 재고를 바꾸지 않습니다.

테스트가 컴파일되지 않을 때는 먼저 import, 생성 시그니처, 필요한 전제 조건을 새 코드에 맞춥니다. 그다음 테스트 이름과 변경 전후의 단언을 비교하면 픽스처 수정 중에 도메인 규칙까지 약해지는 일을 피할 수 있습니다. 이 실습 변경은 재고 검증 테스트의 호환성을 맞춘 작업이며, 정산 계산 규칙의 구현 근거로 사용하지 않습니다.

실제 HTTP 경계의 검증은 [재고 오류 응답](../../domain-modeling/orders/stock-error.md)에서 이어집니다.

## 관련 글

- [DDD · 재고 수량 검증과 오류 응답](../../domain-modeling/orders/study-stock-validation.md)
- [정산 · 브랜치 통합 후 재고 테스트 복구](study-settlement-tests.md)
