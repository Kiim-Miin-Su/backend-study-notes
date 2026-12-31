---
aliases: ["obsidian/elasticsearch", "search/elasticsearch"]
publish: true
title: "Elasticsearch"
tags: ["개념"]
---

> [!info] 이 글에 대해
> 실습하며 다룬 주제를 AI가 정리했다. 코드와 이름, 숫자는 설명을 위해 새로 만든 온라인 서점 예시다.

> [!abstract] 요약
> 원본은 DB에 두고, 검색에 필요한 내용만 Elasticsearch로 옮겨 찾는다. 그래서 필드 타입을 쓰임새에 맞게 고르고, DB와 어긋났을 때 다시 맞추는 방법이 필요하다.

## 필드 타입은 쓰임새로 고른다

| 쓰임새 | 타입 | 예 |
| --- | --- | --- |
| 문장을 단어로 잘라 찾기 | `text` | 책 제목, 소개 |
| 값이 같은 것만 거르기 | `keyword` | 판매 상태, 분야 |
| 크기를 비교하거나 순위에 쓰기 | `long` | 판매량 |
| 뜻이 가까운 것 찾기 | `dense_vector` | 소개 글의 벡터 |

```json
{
  "mappings": {
    "properties": {
      "title":        { "type": "text" },
      "status":       { "type": "keyword" },
      "sales":        { "type": "long" },
      "intro_vector": { "type": "dense_vector", "dims": 3 }
    }
  }
}
```

`dims`는 예시라서 3으로 줄였다. 실제로는 쓰는 모델이 만드는 숫자의 개수와 같아야 한다.

## 찾기와 거르기를 나눈다

- **찾기(`must`)**: 검색어와 얼마나 잘 맞는지 점수를 매긴다.
- **거르기(`filter`)**: 판매 중인지, 가격이 범위 안인지만 본다. 점수에는 영향을 주지 않는다.
- **순위 다듬기**: 판매량을 점수에 더할 때는 로그를 씌운다. 많이 팔린 책 하나가 모든 검색에서 1위가 되는 일을 줄인다.

```json
{
  "query": {
    "bool": {
      "must":   { "match": { "title": "산책" } },
      "filter": { "term": { "status": "ON_SALE" } }
    }
  }
}
```

## DB와 맞추는 방법

1. 책을 저장하고 DB 커밋이 끝난 뒤에 색인한다. 먼저 색인하면 저장이 취소된 책이 검색에 나올 수 있다.
2. 문서 id를 책 id로 쓴다. 같은 책을 다시 색인해도 덮어쓰기만 한다.
3. 전체를 다시 색인하는 기능을 만들어 둔다. 빠진 책이 있으면 이것으로 맞춘다.

색인이 빠지는 것 자체를 막으려면 [트랜잭셔널 아웃박스](../../backend/events/msa-outbox.md)를 쓴다.

> [!warning] 확인하지 않은 것
> 위 요청은 JSON 형식만 확인했고 Elasticsearch에서 실행하지 않았다.

## 관련 글

- [검색 색인 누락을 백필로 보완하는 흐름](indexing-and-backfill.md)
- [하이브리드 검색](hybrid-search.md)
