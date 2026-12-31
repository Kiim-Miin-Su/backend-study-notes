---
publish: true
title: "학습노트 모음"
---

# 학습노트 모음

백엔드 학습 내용을 주제별로 찾을 수 있습니다.

## HTTP와 API

- [Spring에서 PATCH의 필드 생략과 null을 어떻게 구분할까?](../http/spring-patch-field-presence.md)

## JPA와 트랜잭션

- [JPA 매핑 · @AttributeOverride로 임베디드 컬럼 재정의](../jpa/jpa-attribute-override.md)
- [JPA 매핑 · @ManyToOne optional과 @JoinColumn nullable의 차이](../jpa/jpa-many-to-one-optional.md)
- [Spring Data JPA · Persistable의 isNew()와 getId()](../jpa/jpa-persistable.md)

### 트랜잭션과 동시성

- [재고가 1개일 때 두 주문이 들어오면? JPA 비관적 락과 MANDATORY](../jpa/transactions/jpa-pessimistic-lock-mandatory.md)
- [외부 API 호출을 Spring 트랜잭션에서 어떻게 분리할까?](../jpa/transactions/spring-transaction-external-api.md)

## DDD와 도메인 모델

- [DDD (도메인 주도 설계)](../ddd/ddd.md)
- [주문할 때의 상품명과 가격은 어디에 저장할까요?](../ddd/order-snapshot.md)
- [정산 브랜치에서 기존 테스트를 어떻게 이어갈까요?](../ddd/settlement-rebase-tests.md)
- [재고 부족이 오류 응답까지 전달되는지 어떻게 확인할까요?](../ddd/stock-error.md)
- [DDD · 주문 상품 스냅샷과 ID 참조](../ddd/study-order-snapshot.md)
- [정산 · 브랜치 통합 후 재고 테스트 복구](../ddd/study-settlement-tests.md)
- [DDD · 재고 수량 검증과 오류 응답](../ddd/study-stock-validation.md)

### 애그리거트

- [DDD · 애그리거트 실습 · 주문 총액 불변식](../ddd/aggregate/ddd-aggregate-practice.md)
- [DDD · 애그리거트](../ddd/aggregate/ddd-aggregate.md)

## 마이크로서비스

- [MSA · 트랜잭셔널 아웃박스 (Outbox)](../msa/msa-outbox.md)
- [MSA (마이크로서비스 아키텍처)](../msa/msa.md)

### 서킷 브레이커

- [MSA · 서킷 브레이커 (Circuit Breaker)](../msa/circuit-breaker/msa-circuit-breaker.md)

### 서비스 설정

- [Config Server에서 로컬 설정을 읽으려면?](../msa/config/config-native.md)
- [MSA · Config Server의 파일 기반 설정](../msa/config/study-config-server.md)

### Saga와 분산 트랜잭션

- [MSA · Saga 패턴](../msa/saga/msa-saga.md)
- [Saga · 보상 트랜잭션](../msa/saga/saga-compensation.md)

## Kafka와 이벤트

- [Kafka](../kafka/kafka-note.md)

## Spring Security

- [인코더를 바꿔도 회원 서비스의 흐름을 유지하려면?](../spring-security/password-encoder.md)
- [Spring Security · 회원 서비스와 비밀번호 인코더 연결](../spring-security/study-password-encoder.md)

## 검색

- [Elasticsearch](../search/elasticsearch.md)
- [하이브리드 검색](../search/hybrid-search.md)

## CS와 설계 원칙

- [의존성 역전 원칙 (DIP)](../cs/dip.md)
- [멱등성](../cs/idempotency.md)

## AI

- [AI 활용](../ai/ai-usage.md)
- [임베딩](../ai/embedding.md)
