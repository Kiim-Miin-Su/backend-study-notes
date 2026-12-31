---
aliases: ["jpa/jpa-persistable"]
publish: true
title: "Spring Data JPA · Persistable의 isNew()와 getId()"
tags: ["공부 기록", "JPA"]
date: "2026-12-28"
---

## 원문

> [!info] AI 대화 · 2026-12-28 17:23
> 코드 리뷰 문서에 단 댓글 · 내 글 1개

### 내가 물은 것

> 이게 있어야 id == null 이 기준이 아닌 isNew()를 기준으로 영속성 관리한다고 했지? 근데 하나 꼭 반드시 overide해야하는게 있지 않았나?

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

- [Spring Data JPA 공식 문서: Persisting Entities](https://docs.spring.io/spring-data/jpa/reference/jpa/entity-persistence.html)

## AI 제안

### AI가 설명한 것 (내가 확인하기 전)

> [!info] 예시 이름
> 클래스, 테이블, 컬럼 이름은 공개용 예시로 바꿨다. 실행 결과에 나오는 이름도 함께 바꿨다.

> [!abstract] 요약
> 꼭 있어야 하는 것은 `getId()`다. 식별자를 직접 만들어 넣는 엔터티는 `Persistable`을 구현해 `isNew()`의 답으로 새 객체를 가린다.

#### 꼭 있어야 하는 것

- **`getId()`**: `Persistable`에는 메서드가 `isNew()`와 `getId()` 둘이고, `isNew()`는 공통 부모인 `ManualIdEntity`가 구현했으므로 엔터티에는 `getId()`가 남는다. 없으면 컴파일되지 않는다.
- **이름이 `id`일 때**: 식별자 필드의 이름이 `id`면 Lombok의 `@Getter`가 `getId()`를 만들어 준다.
- **이름이 다를 때**: 직접 쓴다. 예를 들어 `Country`는 키가 `code`라서 `getId()`에서 `code`를 돌려준다.

#### `save()`가 새 객체를 가리는 기준

- **`save()`**: 새 객체면 `persist`, 아니면 `merge`를 부른다.
- **기본 기준**: `@Version` 필드가 `Long` 같은 객체 타입이면 그 값이 null인지로, 그런 필드가 없으면 식별자가 null인지로 새 객체를 가린다. `long version`은 기본형이라 기준이 되지 못한다.
- **식별자를 직접 만들면**: 식별자가 늘 있어서 새 객체도 저장된 것으로 보고 `merge`로 간다. 그러면 SELECT가 한 번 더 나가고, 넘긴 객체가 아닌 복사본이 관리된다.
- **`Persistable`을 구현하면**: `isNew()`의 답을 따른다. `@PostPersist`와 `@PostLoad`에서 저장된 객체라고 표시해 두어야, 저장했거나 DB에서 읽어 온 객체를 새 객체로 보지 않는다.

```java
@Entity
@Getter
public class Country extends ManualIdEntity<String> {
    @Id
    private String code;        // 이름이 id가 아니다

    @Override
    public String getId() {     // 그래서 직접 쓴다
        return code;
    }
}
```

공식 문서와 프로젝트 코드를 읽고 확인했다.

> [!warning] 확인하지 않은 것
> SELECT가 한 번 더 나가는 것은 실행해 보지 않았다.

## 관련 글

- [JPA 식별자가 필요한 시점과 생성 전략](id-generation-and-persist-timing.md)
- [외부 API 호출을 Spring 트랜잭션에서 어떻게 분리할까?](../transactions/spring-transaction-external-api.md)
