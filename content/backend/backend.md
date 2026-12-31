---
publish: true
title: "백엔드 설계"
---

# 백엔드 설계

## 도메인 모델과 애그리거트

- [DDD (도메인 주도 설계)](domain-modeling/ddd.md)
- [DDD에서 컨텍스트 맵과 코드 경계 잡기](domain-modeling/context-maps-and-layer-boundaries.md)
- [DDD · 애그리거트](domain-modeling/ddd-aggregate.md)
- [DDD · 애그리거트 실습 · 주문 총액 불변식](domain-modeling/ddd-aggregate-practice.md)
- [장바구니 항목은 누가 바꿔야 할까요?](domain-modeling/cart-aggregate.md)
- [결제 상태 전이는 어디서 검증할까요?](domain-modeling/payment-state.md)

### 주문 스냅샷과 재고 검증

- [주문할 때의 상품명과 가격은 어디에 저장할까요?](domain-modeling/orders/order-snapshot.md)
- [DDD · 주문 상품 스냅샷과 ID 참조](domain-modeling/orders/study-order-snapshot.md)
- [재고 부족이 오류 응답까지 전달되는지 어떻게 확인할까요?](domain-modeling/orders/stock-error.md)
- [DDD · 재고 수량 검증과 오류 응답](domain-modeling/orders/study-stock-validation.md)

## JPA 매핑과 영속성

- [JPA 매핑 · @AttributeOverride로 임베디드 컬럼 재정의](persistence/jpa-attribute-override.md)
- [JPA 매핑 · @ManyToOne optional과 @JoinColumn nullable의 차이](persistence/jpa-many-to-one-optional.md)
- [Spring Data JPA · Persistable의 isNew()와 getId()](persistence/jpa-persistable.md)
- [JPA 식별자가 필요한 시점과 생성 전략](persistence/id-generation-and-persist-timing.md)

## 트랜잭션과 동시성

- [외부 API 호출을 Spring 트랜잭션에서 어떻게 분리할까?](transactions/spring-transaction-external-api.md)
- [재고가 1개일 때 두 주문이 들어오면? JPA 비관적 락과 MANDATORY](transactions/jpa-pessimistic-lock-mandatory.md)

### 정산 배치와 재시작

- [Spring Batch 청크의 커밋과 재시작 지점](transactions/settlement/spring-batch-chunk-and-restart.md)
- [정산 브랜치에서 기존 테스트를 어떻게 이어갈까요?](transactions/settlement/settlement-rebase-tests.md)
- [정산 · 브랜치 통합 후 재고 테스트 복구](transactions/settlement/study-settlement-tests.md)

## 마이크로서비스와 서비스 탐색

- [MSA (마이크로서비스 아키텍처)](distributed-systems/msa.md)
- [서비스 이름을 실제 주소로 바꾸는 과정](distributed-systems/service-discovery-and-gateway.md)
- [Gateway는 주문 서비스 주소를 어떻게 찾을까요?](distributed-systems/gateway-routing.md)

### 서비스 설정

- [Config Server에서 로컬 설정을 읽으려면?](distributed-systems/service-config/config-native.md)
- [MSA · Config Server의 파일 기반 설정](distributed-systems/service-config/study-config-server.md)
- [공통 상수와 운영 설정을 나누는 기준](distributed-systems/service-config/shared-constants-and-runtime-config.md)

### 동기 호출과 장애 격리

- [동기 호출의 타임아웃과 재시도 판단](distributed-systems/resilience/synchronous-call-failures.md)
- [MSA · 서킷 브레이커 (Circuit Breaker)](distributed-systems/resilience/msa-circuit-breaker.md)
- [결제 지연에 서킷 브레이커를 적용하면 무엇이 달라질까요?](distributed-systems/resilience/payment-circuit-breaker.md)

### Saga와 분산 트랜잭션

- [MSA · Saga 패턴](distributed-systems/consistency/msa-saga.md)
- [Saga · 보상 트랜잭션](distributed-systems/consistency/saga-compensation.md)

## Kafka와 이벤트 발행

- [Kafka](events/kafka-note.md)
- [Kafka 이벤트에서 업무 ID와 중복 판정 키 나누기](events/event-identity-and-retries.md)
- [MSA · 트랜잭셔널 아웃박스 (Outbox)](events/msa-outbox.md)
- [멱등성](events/idempotency.md)

## Spring Security와 서비스 인증

- [인코더를 바꿔도 회원 서비스의 흐름을 유지하려면?](security/password-encoder.md)
- [Spring Security · 회원 서비스와 비밀번호 인코더 연결](security/study-password-encoder.md)
- [서비스 경계에서 인증 정보와 접근 권한 확인하기](security/service-identity-and-authorization.md)
