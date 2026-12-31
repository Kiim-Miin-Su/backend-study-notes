---
aliases: ["jpa/jpa-attribute-override"]
publish: true
title: "JPA 매핑 · @AttributeOverride로 임베디드 컬럼 재정의"
tags: ["공부 기록", "JPA"]
date: "2026-12-29"
---

## 원문

> [!info] AI 대화 · 2026-12-29 14:25
> 코드 리뷰 문서에 단 댓글 · 내 글 1개

### 내가 물은 것

> 이게 무슨뜻이지? AttributeOverride?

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

- [Jakarta Persistence 3.2 API: AttributeOverride](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/AttributeOverride.html)

## AI 제안

### AI가 설명한 것 (내가 확인하기 전)

> [!info] 예시 이름
> 클래스, 테이블, 컬럼 이름은 공개용 예시로 바꿨다. 실행 결과에 나오는 이름도 함께 바꿨다.

> [!abstract] 요약
> `@AttributeOverride`는 끼워 넣은 값 객체의 컬럼 이름을 이 필드에서만 바꿔 쓴다. 같은 값 객체를 여러 곳에서 다른 컬럼 이름으로 쓸 때 필요하다.

#### 뜻

- **값 객체의 저장**: `@Embedded`로 끼워 넣은 값 객체(`@Embeddable` 클래스)는 자기 테이블이 없고, 자기를 가진 엔터티의 테이블에 컬럼으로 저장된다. 컬럼 이름은 값 객체 안의 `@Column`이 정한다.
- **`@AttributeOverride`**: 그 컬럼을 이 필드에서만 다른 컬럼으로 바꿔 쓴다. 적지 않으면 값 객체에 적힌 원래 컬럼 그대로 저장된다.
- **`name`과 `column`**: `name`은 값 객체 안의 필드 이름(자바 이름)이고, `column`은 이 엔터티의 테이블에서 쓸 컬럼이다.
- **여러 번 붙이기**: 한 필드에 여러 번 붙일 수 있다(`@Repeatable`). 바꿀 필드마다 한 줄씩 쓴다.
- **바뀌는 범위**: 자바 타입은 값 객체에 정한 그대로이고 컬럼만 바뀐다.

#### 실제 코드에 적용하면

`StoredFile`(컬럼 `file_key`, `file_hash`) 하나를 자리마다 다른 컬럼 이름으로 바꿔 쓴다.

| 쓰는 곳 | 바꿔 쓰는 컬럼 |
| --- | --- |
| `Product.cover` | `cover_*` |
| `Category.thumbnail` | `thumbnail_*` |
| `Contract.source` | `source_*` |

- **다시 적는 속성**: 프로젝트 코드는 바꿔 쓰는 `@Column`에 `length = 64`를 다시 적고, 필수인 계약서 원본(`source`)에는 `nullable = false`를 여기서 더한다.
- **빼면 생기는 일**: Hibernate가 `product`에서 `file_key` 컬럼을 찾는데 테이블에는 `cover_file_key`만 있다. `ddl-auto: validate`라서 애플리케이션이 시작할 때 실패한다.

```java
@Embeddable
public class StoredFile {
    @Column(name = "file_key")
    private String fileKey;

    @Column(name = "file_hash", length = 64)
    private String fileHash;
}

@Entity
public class Product {
    @Embedded
    @AttributeOverride(name = "fileKey", column = @Column(name = "cover_file_key"))
    @AttributeOverride(name = "fileHash", column = @Column(name = "cover_file_hash", length = 64))
    private StoredFile cover;     // product의 cover_file_key, cover_file_hash에 저장된다
}
```

공식 문서와 프로젝트 코드를 읽고 확인했다.

> [!warning] 확인하지 않은 것
> `@AttributeOverride`나 `length`를 빼고 실행해 보지는 않았다.

## 관련 글

- [JPA 매핑 · @ManyToOne optional과 @JoinColumn nullable의 차이](jpa-many-to-one-optional.md)
