---
aliases: ["ddd/payment-state"]
publish: true
title: "결제 상태 전이는 어디서 검증할까요?"
description: "Payment의 전이 검증과 상태 대입을 함께 테스트하는 방법"
tags: ["DDD", "Java"]
---

결제 승인 코드가 예외 없이 끝났는데 조회하면 여전히 `READY`라면 어디를 확인해야 할까요? 실습에서는 전이 허용 여부를 검사한 뒤 `status`에 다음 값을 실제로 대입하는 부분과, 그 결과를 읽는 테스트를 함께 확인했습니다.

## 1. 전이 규칙과 상태 변경을 이어 붙이기

`Payment.transitionTo`는 현재 상태의 `canTransitionTo`로 요청한 전이를 확인합니다. 허용된 경우에만 다음 상태를 대입합니다. 아래는 검증과 대입의 순서를 보이기 위해 줄인 예시입니다.

```java
class Payment {
    private PaymentStatus status;

    public void transitionTo(PaymentStatus next) {
        if (!status.canTransitionTo(next)) {
            throw new IllegalStateException("허용되지 않는 상태 전이입니다.");
        }
        status = next;
    }
}
```

## 2. 성공 뒤 상태와 실패 뒤 상태를 모두 읽기

| 시작 상태 | 전이 시도 | 확인할 결과 |
| --- | --- | --- |
| `READY` | `PAID` | 상태가 `PAID`로 바뀜 |
| `READY` | `FAILED` | 상태가 `FAILED`로 바뀜 |
| `PAID` | `PAID` 또는 `FAILED` | 예외가 발생하고 상태는 `PAID` |

성공 케이스에서 최종 상태를 단언하면 검사만 끝나고 대입이 빠진 구현을 발견할 수 있습니다. 거부 케이스에서는 예외와 최종 상태를 함께 확인하면 검증 전에 값부터 바꾸는 실수를 잡을 수 있습니다.

같은 요청의 중복 청구를 막으려면 서비스 경계에서 요청 식별자와 처리 기록을 별도로 설계해야 합니다. 이 예시의 검증 범위는 결제 객체 한 개가 허용된 상태로만 이동하는지입니다. [장바구니 규칙과 테스트](cart-aggregate.md)

## 관련 글

- [멱등성](../events/idempotency.md)
- [Saga · 보상 트랜잭션](../distributed-systems/consistency/saga-compensation.md)
