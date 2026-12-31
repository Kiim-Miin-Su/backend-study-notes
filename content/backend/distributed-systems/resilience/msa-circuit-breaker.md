---
aliases: ["obsidian/msa-circuit-breaker", "msa/circuit-breaker/msa-circuit-breaker"]
publish: true
title: "MSA · 서킷 브레이커 (Circuit Breaker)"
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

- PART_OF [MSA](../msa.md)

## AI 제안

> [!abstract] 커밋으로 복습하기
> 주문 모듈에 Resilience4j 의존성과 `SERVICE_UNAVAILABLE` 예외 매핑을 추가한 커밋을 확인했습니다. 수업의 `PaymentHttpClient`를 기준으로 3초 시간 제한이 발생한 호출과 회로가 열려 결제 서비스까지 도달하지 않은 호출을 로그로 구분해 보세요.
>
> **커밋 근거** · 2caaa3b · `lectures/msa/step5-done`의 수업 클라이언트와 설정

## 관련 글

- [결제 지연에 서킷 브레이커를 적용하면 무엇이 달라질까요?](payment-circuit-breaker.md)
- [동기 호출의 타임아웃과 재시도 판단](synchronous-call-failures.md)
