---
aliases: ["obsidian/hybrid-search", "search/hybrid-search"]
publish: true
title: "하이브리드 검색"
tags: ["개념"]
---

> [!info] 이 글에 대해
> 실습하며 다룬 주제를 AI가 정리했다. 코드와 이름, 숫자는 설명을 위해 새로 만든 온라인 서점 예시다.

> [!abstract] 요약
> 키워드 검색과 벡터 검색을 따로 돌린 뒤 순위를 합치는 방법이다. 점수가 아니라 순위만 쓰면 크기가 다른 두 점수를 맞출 필요가 없다.

## 두 검색이 맡는 일

|  | 키워드 검색 | 벡터 검색 |
| --- | --- | --- |
| 찾는 기준 | 같은 단어 | 가까운 뜻 |
| 잘하는 것 | 정확한 책 제목, 판 번호 | 다른 말로 쓴 검색어 |
| 약한 것 | 글에 없는 단어 | 이름이 비슷한 책 구분 |

## 순위를 합치는 방법 (RRF)

책마다 `1 / (60 + 순위)`를 두 검색에서 구해 더한다. 60은 Elasticsearch의 기본값이고 바꿀 수 있다([Elastic 문서](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion)).

| 책 | 키워드 순위 | 벡터 순위 | 합친 점수 |
| --- | --- | --- | --- |
| A | 1위 | 10위 | 1/61 + 1/70 = 0.0307 |
| B | 3위 | 3위 | 1/63 + 1/63 = 0.0317 |
| C | 1위 | 없음 | 1/61 = 0.0164 |

한쪽에서만 1위인 책보다 양쪽에서 고르게 높은 B가 앞선다.

## 거르는 조건은 양쪽에 넣는다

판매 중인 책만 보여 주려면 키워드 쪽과 벡터 쪽에 모두 `filter`를 넣어야 한다. 한쪽에만 넣으면 다른 쪽에서 판매가 끝난 책이 들어온다.

```json
{
  "retriever": {
    "rrf": {
      "retrievers": [
        { "standard": { "query": { "bool": {
            "must":   { "match": { "title": "위로" } },
            "filter": { "term": { "status": "ON_SALE" } }
        } } } },
        { "knn": {
            "field": "intro_vector",
            "query_vector": [0.12, -0.53, 0.08],
            "k": 20,
            "num_candidates": 100,
            "filter": { "term": { "status": "ON_SALE" } }
        } }
      ],
      "rank_constant": 60,
      "rank_window_size": 20
    }
  }
}
```

함께 볼 글: [임베딩](embedding.md) · [Elasticsearch](elasticsearch.md) · [AI 활용](../llm/ai-usage.md)

> [!warning] 확인하지 않은 것
> - 위 요청은 JSON 형식만 확인했고 Elasticsearch에서 실행하지 않았다.
> - Elastic은 RRF에 유료(Enterprise) 또는 체험판 라이선스가 필요하다고 [설명한다](https://www.elastic.co/search-labs/blog/elasticsearch-retrievers-ga-8-16-0). 예전 글이라 쓰기 전에 지금 조건을 확인해야 한다.
