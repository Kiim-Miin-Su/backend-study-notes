---
aliases: ["obsidian/study-stock-validation", "ddd/study-stock-validation"]
publish: true
title: "DDD · 재고 수량 검증과 오류 응답"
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

- STUDIES [DDD (도메인 주도 설계)](../ddd.md)

## AI 제안

> [!abstract] 커밋으로 복습하기
> 차감 후 재고와 요청 수량을 혼동하던 조건을 `quantity <= 0` 검사로 고쳤습니다. 서비스 분리 커밋에는 `P003` 재고 부족 코드가 추가됐지만, 컨트롤러의 `ApiResponse.fail(...)` 반환값이 버려지는 경로가 남아 있었습니다. 도메인 상태와 HTTP 오류 본문을 따로 검사해야 하는 사례입니다.
>
> **커밋 근거** · c2d4cef · 7c0e66b · 1fc2124

## 관련 글

- [재고 부족이 오류 응답까지 전달되는지 어떻게 확인할까요?](stock-error.md)
- [재고가 1개일 때 두 주문이 들어오면? JPA 비관적 락과 MANDATORY](../../transactions/jpa-pessimistic-lock-mandatory.md)
- [정산 브랜치에서 기존 테스트를 어떻게 이어갈까요?](../../transactions/settlement/settlement-rebase-tests.md)
