---
aliases: ["obsidian/idempotency", "cs/idempotency"]
publish: true
title: "멱등성"
tags: ["개념"]
---

> [!info] 이 글에 대해
> 실습하며 다룬 주제를 AI가 정리했다. 코드와 이름, 숫자는 설명을 위해 새로 만든 온라인 서점 예시다.

> [!abstract] 요약
> 같은 요청을 여러 번 보내도 한 번 보낸 것과 결과가 같은 성질이다. 요청마다 키를 붙이면 두 번째 요청이 첫 번째 결과를 그대로 받게 할 수 있다.

## 없으면 생기는 문제

포인트 5,000점을 충전했는데 응답이 끊겼다고 하자. 사용자는 실패한 줄 알고 다시 누르고, 서버는 새 요청으로 보고 5,000점을 또 넣는다.

- **버튼을 막는 것으로는 부족하다**: 네트워크 재시도나 창 두 개에서 보낸 요청은 막지 못한다.
- **한도 검사로도 부족하다**: 한도가 100,000점이면 5,000점을 두 번 넣어도 통과한다.

## 요청 키로 판단하기

요청을 보내는 쪽이 충전 한 건마다 새 키를 만들고, 다시 보낼 때는 같은 키를 쓴다.

| 요청 키 | 내용 | 서버의 답 |
| --- | --- | --- |
| 처음 보는 키 | — | 충전하고 결과를 저장한다 |
| 저장된 키 | 같다 | 충전하지 않고 앞선 결과를 돌려준다 |
| 저장된 키 | 다르다 | 409. 어느 쪽이 맞는지 서버가 고르지 않는다 |

## 동시에 와도 한 줄만 남기기

먼저 찾아보고 없으면 저장하는 방식은 두 요청이 동시에 오면 둘 다 '없다'고 볼 수 있다. 그래서 DB의 유니크 제약에 맡긴다.

```sql
CREATE TABLE point_charge (
    request_key uuid PRIMARY KEY,      -- 같은 키는 한 줄만
    member_id   bigint NOT NULL,
    amount      integer NOT NULL
);

INSERT INTO point_charge (request_key, member_id, amount)
VALUES ('0d2f6a52-7c1b-4a38-9f10-5b6e2c8d4a71', 7, 5000)
ON CONFLICT (request_key) DO NOTHING;  -- 이미 있으면 0건
```

PostgreSQL에서 두 번 실행해 두 번째가 0건인 것을 확인했다. 0건이면 저장된 줄을 읽어 내용이 같은지 비교하고 위 표대로 답한다. 포인트 잔액을 바꾸는 일은 이 `INSERT`와 같은 트랜잭션에 넣는다.

## 멱등한 작업과 아닌 작업

| 작업 | 두 번 실행하면 | 멱등한가 |
| --- | --- | --- |
| 재고를 10으로 정하기 | 그대로 10 | 그렇다 |
| 재고에 1 더하기 | 2가 늘어난다 | 아니다 |
| 같은 id로 문서 덮어쓰기 | 문서 하나 | 그렇다 |

되돌리는 작업에서 왜 중요한지는 [보상 트랜잭션](../distributed-systems/consistency/saga-compensation.md)에 적었다.

## 관련 글

- [결제 상태 전이는 어디서 검증할까요?](../domain-modeling/payment-state.md)
- [Spring Batch 청크의 커밋과 재시작 지점](../transactions/settlement/spring-batch-chunk-and-restart.md)
- [동기 호출의 타임아웃과 재시도 판단](../distributed-systems/resilience/synchronous-call-failures.md)
- [Kafka 이벤트에서 업무 ID와 중복 판정 키 나누기](event-identity-and-retries.md)
