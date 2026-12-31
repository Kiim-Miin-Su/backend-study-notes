---
aliases: ["jpa/jpa-many-to-one-optional"]
publish: true
title: "JPA 매핑 · @ManyToOne optional과 @JoinColumn nullable의 차이"
tags: ["공부 기록", "JPA"]
date: "2026-12-29"
---

## 원문

> [!info] AI 대화 · 2026-12-29 14:36
> 코드 리뷰 문서에 단 댓글 · 내 글 2개

### 내가 물은 것

> optional은 뭐지?

> 다른 층에서 말해주는 건 이제 알았네. 학습 노트에 업데이트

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

- [Jakarta Persistence 3.2 API: ManyToOne](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/ManyToOne.html)
- [Jakarta Persistence 3.2 API: JoinColumn](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/JoinColumn.html)
- [Hibernate ORM 7.2 Javadoc: ValidationSettings](https://docs.hibernate.org/orm/7.2/javadocs/org/hibernate/cfg/ValidationSettings.html) (`hibernate.check_nullability`)

## AI 제안

### AI가 설명한 것 (내가 확인하기 전)

> [!info] 예시 이름
> 클래스, 테이블, 컬럼 이름은 공개용 예시로 바꿨다. 실행 결과에 나오는 이름도 함께 바꿨다.

> [!abstract] 요약
> `optional = false`와 `nullable = false`는 같은 사실("주문 없는 주문 항목은 없다")을 객체 쪽과 컬럼 쪽에서 말한다. 이 프로젝트에서 null을 실제로 막는 것은 DB다.

#### 두 속성의 차이

| 구분 | `@ManyToOne`의 `optional` | `@JoinColumn`의 `nullable` |
| --- | --- | --- |
| 정하는 것 | 이 관계가 비어 있어도 되는지 | FK 컬럼이 NULL을 받는지 |
| 기본값 | `true`(비어도 됨) | `true` |
| `false`의 뜻 | 관계가 항상 있어야 한다 | 컬럼 `order_id`가 NOT NULL이다 |
| 말하는 층 | 자바 객체 쪽의 규칙: 필드 `order`가 null이면 안 된다 | DB 쪽의 사실 |

둘은 같은 사실을 다른 층에서 말한다. 그래서 보통 함께 적는다.

#### 이 프로젝트에서 null을 막는 곳

- **테이블을 만드는 것**: 이 프로젝트의 테이블은 Flyway 마이그레이션이 만든다(`ddl-auto: validate`). 엔터티에 `nullable = false`라고 적는다고 NOT NULL이 생기지 않는다.
- **실제 NOT NULL**: 마이그레이션의 `order_id uuid NOT NULL`이다. 엔터티의 표기는 그 사실을 코드에도 적어 둔 것이다.
- **기본 설정에서 저장하면**: `order`가 null인 주문 항목을 저장하면 Hibernate가 INSERT를 그대로 보내고 PostgreSQL이 NOT NULL로 거절한다. null을 실제로 막는 것은 DB다.
- **`hibernate.check_nullability`**: Hibernate에는 SQL을 보내기 전에 막는 검사가 따로 있다. Bean Validation이 클래스패스에 있으면 기본으로 꺼지는데, 이 프로젝트에는 `spring-boot-starter-validation`이 있어서 꺼져 있다.
- **그 설정을 켜면**: `true`로 켜면 `persist`에서 바로 `PropertyValueException`이 나고 INSERT는 나가지 않는다.

#### 처음 설명에서 고친 것

AI의 처음 설명은 "`order`가 null이면 Hibernate가 DB에 보내기 전에 오류를 낸다"였다. 이 프로젝트의 기본 설정에서는 틀린 말이었고, 실행해 본 뒤 위와 같이 고쳤다.

```java
@Entity
public class OrderItem {
    @ManyToOne(fetch = FetchType.LAZY, optional = false)                   // 객체 쪽: order는 null이면 안 된다
    @JoinColumn(name = "order_id", nullable = false, updatable = false)   // 컬럼 쪽: order_id는 NOT NULL
    private Order order;
}
```

```text
기본 설정 (check_nullability 꺼짐)
  Hibernate가 insert into order_item (...) 을 보낸다
  PostgreSQL: null value in column "order_id" of relation "order_item" violates not-null constraint
  결과: org.hibernate.exception.ConstraintViolationException

hibernate.check_nullability=true
  결과: org.hibernate.PropertyValueException: not-null property references a null or transient value ... OrderItem.order
  INSERT를 보내지 않는다
```

공식 문서를 읽었고, 임시 테스트(PostgreSQL 16, 초안 코드)로 `order`가 null인 주문 항목을 두 설정에서 저장해 확인했다.

> [!warning] 확인하지 않은 것
> `optional = false`와 `nullable = false` 중 하나만 적었을 때의 차이와, 함께 읽을 때 inner join을 쓰는지는 실행해 보지 않았다.

## 관련 글

- [JPA 매핑 · @AttributeOverride로 임베디드 컬럼 재정의](jpa-attribute-override.md)
- [DDD · 주문 상품 스냅샷과 ID 참조](../domain-modeling/orders/study-order-snapshot.md)
- [관계형 모델의 키와 SQL 조회 순서](../../data-ai/datasets/sql-and-relational-models.md)
