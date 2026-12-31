---
aliases: ["obsidian/msa-outbox", "msa/msa-outbox"]
publish: true
title: "MSA · 트랜잭셔널 아웃박스 (Outbox)"
tags: ["개념"]
---

> [!info] 이 글에 대해
> 실습하며 다룬 주제를 AI가 정리했다. 코드와 이름, 숫자는 설명을 위해 새로 만든 온라인 서점 예시다.

> [!abstract] 요약
> 데이터를 저장할 때 '나중에 알려야 할 일'도 같은 트랜잭션에 기록해 두는 방법이다. 저장은 됐는데 알림이 사라지는 일을 막는다.

## 없으면 생기는 문제

책을 DB에 저장한 뒤 검색 서버에도 알려야 한다고 하자. 두 곳은 한 트랜잭션으로 묶을 수 없다.

| 순서 | 중간에 서버가 꺼지면 |
| --- | --- |
| 먼저 알리고 저장 | 저장되지 않은 책이 검색에 나온다 |
| 먼저 저장하고 알림 | 저장된 책이 검색에 나오지 않는다 |

커밋이 끝난 뒤 알리는 방식은 두 번째에 해당한다. 알려야 한다는 사실이 메모리에만 있어서 서버와 함께 사라진다.

## 아웃박스로 바꾸면

1. 책과 '알릴 일'을 한 트랜잭션에 저장한다. 둘 다 저장되거나 둘 다 취소된다.
2. 별도 작업이 아직 보내지 않은 줄을 주기적으로 읽어 보낸다.
3. 보내는 데 성공한 줄만 표시한다. 실패한 줄은 남아서 다음 차례에 다시 보낸다.

```sql
BEGIN;
INSERT INTO book (id, title, stock) VALUES (7, '비 오는 날의 산책', 10);
INSERT INTO outbox (topic, target_id) VALUES ('book.changed', 7);
COMMIT;

-- 별도 작업이 주기적으로 실행한다
SELECT id, topic, target_id
  FROM outbox
 WHERE sent_at IS NULL
 ORDER BY id
 LIMIT 100;
```

## 같은 알림이 두 번 갈 수 있다

보낸 뒤 표시하기 전에 서버가 꺼지면 다음 차례에 같은 줄을 또 보낸다. 아웃박스는 '적어도 한 번'을 보장하고 '딱 한 번'은 보장하지 않는다. 그래서 받는 쪽이 [멱등성](idempotency.md)을 갖춰야 한다.

## 함께 정할 것

- **얼마나 자주 볼지**: 자주 볼수록 빨리 전해지지만 DB를 더 읽는다.
- **지난 줄을 언제 지울지**: 표시한 줄을 그대로 두면 테이블이 계속 커진다.
- **계속 실패하는 줄**: 몇 번 실패하면 따로 빼서 사람이 보게 한다. 그대로 두면 뒤의 줄이 밀릴 수 있다.

함께 볼 글: [Elasticsearch](../../data-ai/search/elasticsearch.md) · [MSA](../distributed-systems/msa.md)

## 관련 글

- [Kafka](kafka-note.md)
- [MSA · Saga 패턴](../distributed-systems/consistency/msa-saga.md)
- [검색 색인 누락을 백필로 보완하는 흐름](../../data-ai/search/indexing-and-backfill.md)
