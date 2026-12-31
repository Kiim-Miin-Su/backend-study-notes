---
aliases: ["obsidian/index", "overview/learning-notes"]
title: 백엔드 학습 노트
publish: true
description: 장바구니의 도메인 규칙에서 결제 서비스의 장애 격리까지
---

강의 실습에서 직접 바꾼 코드와 기존 과제의 검증 기준을 바탕으로, 도메인 규칙을 어디에 두고 서비스 사이에서 실패를 어떻게 다루는지 정리합니다.

## 학습 주제

- [웹 개발](web/web.md)
- [백엔드 설계](backend/backend.md)
- [인프라와 배포](platform/platform.md)
- [데이터와 AI](data-ai/data-ai.md)
- [컴퓨터 과학과 학습](foundations/foundations.md)

## 도메인 안에서 지키는 규칙

- [장바구니 항목은 누가 바꿔야 할까요?](backend/domain-modeling/cart-aggregate.md) 장바구니가 수량을 검증하고, 항목을 삭제할 때 양쪽 참조를 함께 정리합니다.
- [결제 상태 전이는 어디서 검증할까요?](backend/domain-modeling/payment-state.md) 허용한 전이만 적용하고, 거부 뒤에도 상태가 유지되는지 확인합니다.
- [주문할 때의 상품명과 가격은 어디에 저장할까요?](backend/domain-modeling/orders/order-snapshot.md) 현재 상품 데이터와 주문 시점 데이터를 분리합니다.
- [재고 부족이 오류 응답까지 전달되는지 어떻게 확인할까요?](backend/domain-modeling/orders/stock-error.md) 수량 검증, 비즈니스 오류, 응답 본문을 각각 점검합니다.

## 변경을 테스트하는 방법

- [인코더를 바꿔도 회원 서비스의 흐름을 유지하려면?](backend/security/password-encoder.md) 회원 등록·로그인과 Spring Security 구현 사이에 인터페이스를 둡니다.
- [정산 브랜치에서 기존 테스트를 어떻게 이어갈까요?](backend/transactions/settlement/settlement-rebase-tests.md) 테스트 픽스처를 새 도메인 API에 맞추면서 기존 단언을 보존합니다.

## 서비스 사이에서 다루는 실패

- [Gateway는 주문 서비스 주소를 어떻게 찾을까요?](backend/distributed-systems/gateway-routing.md) 경로 매칭, Eureka 등록, 실제 요청 도착을 나눠 점검합니다.
- [결제 지연에 서킷 브레이커를 적용하면 무엇이 달라질까요?](backend/distributed-systems/resilience/payment-circuit-breaker.md) 응답 대기 시간과 호출 차단을 구분하고 실패 응답을 확인합니다.
- [Config Server에서 로컬 설정을 읽으려면?](backend/distributed-systems/service-config/config-native.md) 서버의 설정 저장소와 클라이언트가 조회하는 설정을 나눠 확인합니다.
