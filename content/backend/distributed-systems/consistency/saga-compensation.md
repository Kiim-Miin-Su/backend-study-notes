---
aliases: ["obsidian/saga-compensation", "msa/saga/saga-compensation"]
publish: true
title: "Saga · 보상 트랜잭션"
tags: ["개념"]
---

> [!info] 이 글에 대해
> 실습하며 다룬 주제를 AI가 정리했다. 코드와 이름, 숫자는 설명을 위해 새로 만든 온라인 서점 예시다.

> [!abstract] 요약
> 이미 커밋된 일을 반대 작업으로 되돌리는 것이다. DB 롤백이 아니라 새 작업이라서, 보상도 실패하거나 두 번 실행될 수 있다.

## 롤백과 다른 점

|  | 롤백 | 보상 트랜잭션 |
| --- | --- | --- |
| 대상 | 아직 커밋하지 않은 변경 | 이미 커밋한 변경 |
| 방법 | DB가 변경을 버린다 | 반대 작업을 새로 실행한다 |
| 남는 기록 | 없다 | 결제와 취소가 모두 남는다 |
| 두 번 실행하면 | 문제없다 | 멱등하지 않으면 값이 틀어진다 |

## 두 번 실행되면 생기는 일

주문을 취소하면서 재고를 되돌리고 결제를 취소한다고 하자.

1. 재고 서비스가 2권을 더하고 커밋한다.
2. 결제 취소가 실패해 주문 취소 전체가 실패로 끝난다.
3. 사용자가 다시 취소하면 재고 서비스가 2권을 또 더한다.

실제 재고보다 2권이 많아진다. '더하기'는 멱등하지 않기 때문이다.

## 한 번만 되돌리기

얼마를 잡아 두었는지 주문별로 기록하고, 그 기록의 상태가 바뀔 때만 재고를 더한다.

```sql
WITH released AS (
    UPDATE stock_hold
       SET status = 'RELEASED'
     WHERE order_id = 1001 AND book_id = 7
       AND status = 'HELD'             -- 두 번째 실행에서는 맞는 줄이 없다
    RETURNING book_id, quantity
)
UPDATE book
   SET stock = stock + released.quantity
  FROM released
 WHERE book.id = released.book_id;
```

PostgreSQL에서 두 번 실행해 재고가 한 번만 늘어나는 것을 확인했다.

## 설계할 때 정할 것

- **되돌릴 수 있는 상태**: 결제가 끝난 것만 취소할 수 있게 하는 식으로 규칙을 정한다.
- **이미 되돌린 것을 또 요청하면**: 오류 대신 성공으로 답하면 다시 시도하기 쉽다.
- **되돌릴 수 없는 일**: 이미 보낸 문자처럼 취소할 수 없는 일은 맨 뒤에 둔다.
- **끝내 실패하면**: 사람이 처리할 수 있게 기록하고 알린다.

함께 볼 글: [Saga 패턴](msa-saga.md) · [멱등성](../../events/idempotency.md)

## 관련 글

- [결제 상태 전이는 어디서 검증할까요?](../../domain-modeling/payment-state.md)
