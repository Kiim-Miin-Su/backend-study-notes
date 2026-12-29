---
aliases: ["obsidian/study-order-snapshot"]
publish: true
title: "DDD · 주문 상품 스냅샷과 ID 참조"
tags: ["공부 기록"]
date: "2026-12-29"
---

## 원문

## 내 기록

### 오늘의 질문

> [!question] 무엇이 궁금했나
> 

### 내가 이해한 내용

> [!abstract] 내 말로 두세 문장
> 

### 직접 해 본 것과 결과

> [!example] 해 본 것과 나온 결과
> 

### 아직 설명하기 어려운 부분

> [!warning] 막힌 곳
> 

### 다음에 확인할 문제

- [ ] 

## 참조

- STUDIES [[ddd|DDD (도메인 주도 설계)]]

## AI 제안

> [!abstract] 커밋으로 복습하기
> `OrderItem`의 `Product` 객체 참조를 `productId`, `productNameSnapshot`, `priceSnapshot`으로 바꿨습니다. `Order`도 `User`와 `Payment` 대신 각각 ID를 저장하도록 변경했습니다. 주문 저장 테스트는 새 팩토리 시그니처에 맞춰 바뀌었습니다.
>
> **커밋 근거** · a17d98d · 7617bfb · 89a0b25
