---
aliases: ["msa/gateway-routing"]
publish: true
title: "Gateway는 주문 서비스 주소를 어떻게 찾을까요?"
description: "Spring Cloud Gateway에서 Path 매칭과 Eureka 등록을 나눠 확인하는 흐름"
tags: ["MSA", "Spring"]
---

`/orders/42`가 Gateway까지 도착했는데 주문 서비스 로그에 남지 않는다면, 먼저 경로가 라우트에 매칭되는지 확인하세요. 그다음 Gateway가 서비스 ID로 실제 인스턴스를 찾을 수 있는지 확인합니다.

## 1. 경로와 서비스 ID를 맞추기

실습에서는 `/orders/**`를 판별 조건으로 두고 목적지에 `lb://order-service`를 사용했습니다. 아래는 라우트 목록에서 주문 경로 한 개를 골라 단순화한 예시입니다.

```yaml
routes:
  - id: order-route
    uri: lb://order-service
    predicates:
      - Path=/orders/**
```

`Path`는 Gateway가 어떤 요청을 이 라우트로 보낼지 결정합니다. `lb://order-service`는 로드밸런서가 등록된 주문 서비스 인스턴스를 조회하도록 지정합니다.

## 2. 요청이 멈춘 위치 확인하기

1. 현재 실행 설정의 라우트에서 경로와 목적지 service ID를 확인합니다. Gateway Actuator 엔드포인트가 노출된 환경이라면 `/actuator/gateway/routes`에서 적용 값을 볼 수 있습니다.
2. Eureka에 해당 서비스가 등록돼 있는지 확인합니다. Config Server에서 설정을 받는 환경에서는 로컬 YAML과 실행 중인 설정을 구분합니다.
3. Gateway를 통해 테스트 요청을 보내고 대상 서비스 로그에서 해당 요청이 도착했는지 확인합니다.

요청의 목적지를 찾은 뒤에도 원격 결제 서비스는 느려지거나 실패할 수 있습니다. 그 구간을 다룬 사례는 [결제 호출의 서킷 브레이커](resilience/payment-circuit-breaker.md)에서 이어집니다. [Spring Cloud Gateway 로드밸런서 문서](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux/global-filters.html#the-reactiveloadbalancerclientfilter)

## 관련 글

- [서비스 이름을 실제 주소로 바꾸는 과정](service-discovery-and-gateway.md)
- [서비스 경계에서 인증 정보와 접근 권한 확인하기](../security/service-identity-and-authorization.md)
