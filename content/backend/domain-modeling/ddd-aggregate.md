---
aliases: ["obsidian/ddd-aggregate", "ddd/aggregate/ddd-aggregate"]
publish: true
title: "DDD · 애그리거트"
tags: ["개념"]
---

## 원문

## 내 기록

### 내 말로 설명한 정의

> [!abstract] 한 문장으로
> 

### 왜 필요한가

> [!question] 없으면 생기는 문제
> 

### 작동 원리 또는 수식과 전제

1. 

### 최소 예제와 반례

> [!example] 맞는 예
> 

> [!failure] 맞지 않는 예
> 

### 적용 한계와 자주 혼동하는 개념

| 헷갈리는 것 | 다른 점 |
| --- | --- |
|  |  |

## 참조

- PART_OF [DDD](ddd.md)

## AI 제안

> [!abstract] 커밋으로 복습하기
> `Cart.removeItem`은 대상 항목을 목록에서 빼고 `assignCart(null)`로 역참조를 끊습니다. `clear()`도 모든 항목의 참조를 먼저 정리합니다. 테스트에서는 삭제 전 항목을 보관한 뒤 목록과 항목 참조를 함께 확인해 보세요.
>
> **커밋 근거** · 971e615 · 9ccf15b

## 관련 글

- [장바구니 항목은 누가 바꿔야 할까요?](cart-aggregate.md)
