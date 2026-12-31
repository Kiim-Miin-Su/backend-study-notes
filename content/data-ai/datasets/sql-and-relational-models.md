---
publish: true
title: "관계형 모델의 키와 SQL 조회 순서"
---

# 관계형 모델의 키와 SQL 조회 순서

관계형 모델은 어떤 행을 식별하는지와 행끼리 어떤 규칙으로 연결되는지부터 정합니다. 주문과 상품처럼 여러 건이 오가는 관계는 주문 항목이라는 교차 테이블로 표현할 수 있습니다. 실제 참조 여부는 외래 키와 제약 조건으로 확인합니다.

## SQL을 읽을 때 보는 순서

행의 출처와 조인을 확인하고, `WHERE` 조건을 적용할 때 어떤 행이 남는지 봅니다. 그룹 집계가 있으면 `GROUP BY` 뒤에 `HAVING`으로 그룹을 고릅니다. 출력 컬럼과 정렬이 무엇인지 마지막에 확인합니다. [PostgreSQL의 테이블 표현식 문서](https://www.postgresql.org/docs/current/queries-table-expressions.html)

금액이나 상태가 비어 있는 행을 집계할 때 `COUNT(*)`와 `COUNT(column)`의 결과를 비교합니다. 전자는 행을 세고 후자는 해당 컬럼 값이 NULL인 행을 세지 않습니다. 정규화에서는 어떤 값이 키에 의존하는지 따져, 한 사실을 여러 곳에서 수정해야 하는 구조를 피합니다.

## 관련 글

- [JPA 매핑 · @ManyToOne optional과 @JoinColumn nullable의 차이](../../backend/persistence/jpa-many-to-one-optional.md)
- [Python으로 결측값과 표 결합을 점검하기](python-pandas-and-statistics.md)
