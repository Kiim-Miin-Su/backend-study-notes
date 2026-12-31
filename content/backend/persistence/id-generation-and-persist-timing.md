---
publish: true
title: "JPA 식별자가 필요한 시점과 생성 전략"
---

# JPA 식별자가 필요한 시점과 생성 전략

객체를 만들자마자 ID가 필요한지, DB 저장 뒤에 생성된 ID를 사용하면 되는지부터 구분합니다. 저장하기 전의 두 엔티티를 연결해야 한다면 같은 트랜잭션에서 객체 연관관계로 설정한 뒤 함께 저장할 수 있는지도 봅니다. 외부 시스템에 이미 전달할 식별자가 필요하다면 요구 시점이 달라집니다.

| 방식 | ID가 생기는 시점의 차이 |
| --- | --- |
| 애플리케이션 할당 | 생성 코드가 값을 넣는 순간 |
| JPA 구현체가 생성하는 UUID | 구현체가 엔티티를 영속화하는 과정 |
| DB의 IDENTITY | INSERT가 실행되어 DB가 식별자를 부여할 때 |

직접 할당한 ID로 인해 Spring Data JPA의 새 엔티티 판정이 달라지는 일은 [Persistable의 isNew와 getId](jpa-persistable.md)에서 이어집니다. 저장 호출이 어떤 SQL을 몇 번 실행하는지는 구현체와 트랜잭션 경계에 따라 비교합니다. 저장 전략을 검증할 때는 `save()` 반환값의 ID, flush 전후 SQL, 전달한 객체와 반환 객체 중 어떤 객체가 관리되는지 함께 확인합니다. [Spring Data JPA의 엔티티 저장 문서](https://docs.spring.io/spring-data/jpa/reference/jpa/entity-persistence.html)
