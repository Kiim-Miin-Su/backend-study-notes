---
aliases: ["jpa/transactions/jpa-pessimistic-lock-mandatory"]
publish: true
title: "재고가 1개일 때 두 주문이 들어오면? JPA 비관적 락과 MANDATORY"
description: "재고가 1개인 상품에 두 주문이 들어올 때 락의 범위와 트랜잭션 전파를 확인하는 예제."
tags: ["Spring", "JPA", "동시성"]
---

재고가 1개 남은 상품에 두 주문이 동시에 들어옵니다. 별도의 동시성 제어가 없으면 두 요청이 모두 재고를 `1`로 읽고 주문을 생성할 수 있습니다. 재고 확인부터 차감까지 같은 재고 행을 한 주문이 처리하도록 하려면 어느 시점에 락을 걸어야 할까요?

이 글에서는 `@Lock(LockModeType.PESSIMISTIC_WRITE)`로 재고를 조회할 때 락을 요청하고, `@Transactional(propagation = Propagation.MANDATORY)`로 재고 차감이 주문 트랜잭션에 참여하도록 구성합니다. 한 주문은 상품 하나를 1개 구매하며, 재고와 주문은 같은 DB에 저장합니다.

## 1. 재고를 조회할 때 쓰기 락 걸기

Spring Data JPA의 `@Lock`은 Repository 조회에 JPA 락 모드를 지정합니다. `PESSIMISTIC_WRITE`를 지정하면 DB에 조회 대상의 쓰기 락을 요청합니다. 이 조회를 실행하려면 활성 트랜잭션이 필요합니다. [Spring Data JPA의 Locking 문서](https://docs.spring.io/spring-data/jpa/reference/jpa/locking.html) · [Jakarta Persistence 명세](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2)

```java
public interface StockRepository extends JpaRepository<Stock, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select s from Stock s where s.productId = :productId")
    Optional<Stock> findByProductIdForUpdate(@Param("productId") Long productId);
}
```

아래 SQL은 상품 `42`의 재고를 조회하면서 락을 거는 예입니다. 실제 SQL은 JPA 구현체와 DB 방언에 따라 달라질 수 있습니다.

```sql
SELECT product_id, quantity
FROM stock
WHERE product_id = 42
FOR UPDATE;
```

**락은 DB가 이 조회를 실행하는 중에 획득하고, 그 락을 획득한 트랜잭션이 커밋하거나 롤백할 때 해제합니다.** 같은 행에 다른 트랜잭션이 이미 충돌하는 락을 보유하고 있으면 조회가 대기할 수 있습니다. PostgreSQL의 행 락은 같은 행을 수정하거나 잠그려는 요청을 막으며, 일반 `SELECT`는 읽을 수 있습니다. [Jakarta Persistence의 비관적 락 명세](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2) · [PostgreSQL 행 잠금 문서](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-ROWS)

## 2. MANDATORY로 주문 트랜잭션에 재고 차감 묶기

`OrderService.placeOrder()`가 재고를 차감한 뒤 주문을 저장합니다. 호출 시점에 이미 열린 트랜잭션이 없으면 기본 전파 방식인 `REQUIRED`가 주문 트랜잭션을 시작합니다. `StockService.reserveOne()`의 `MANDATORY`는 호출될 때 이미 활성화된 트랜잭션에만 참여합니다. 두 서비스는 Spring 빈이며, 같은 트랜잭션 매니저를 사용합니다. 아래 코드에서 import와 주문 엔티티 및 주문 저장소 구현은 생략했습니다. [Spring의 `@Transactional` 문서](https://docs.spring.io/spring-framework/reference/7.0/data-access/transaction/declarative/annotations.html)

```java
@Service
public class OrderService {

    private final StockService stockService;
    private final OrderRepository orderRepository;

    public OrderService(StockService stockService, OrderRepository orderRepository) {
        this.stockService = stockService;
        this.orderRepository = orderRepository;
    }

    @Transactional
    public void placeOrder(Long productId) {
        stockService.reserveOne(productId);
        orderRepository.save(new PurchaseOrder(productId));
    }
}
```

```java
@Service
public class StockService {

    private final StockRepository stockRepository;

    public StockService(StockRepository stockRepository) {
        this.stockRepository = stockRepository;
    }

    @Transactional(propagation = Propagation.MANDATORY)
    public void reserveOne(Long productId) {
        Stock stock = stockRepository.findByProductIdForUpdate(productId)
                .orElseThrow();
        stock.decreaseOne();
    }
}
```

`Stock.decreaseOne()`은 락을 얻은 상태에서 재고를 확인하고, 1개 이상이면 차감합니다. 재고가 부족해 예외가 나면 주문 트랜잭션이 롤백됩니다. 주문 저장에서 런타임 예외가 전파되는 경우에도 같은 트랜잭션의 재고 차감이 함께 롤백됩니다. [Spring의 롤백 규칙](https://docs.spring.io/spring-framework/reference/7.0/data-access/transaction/declarative/rolling-back.html)

```java
@Entity
@Table(name = "stock")
public class Stock {

    @Id
    @Column(name = "product_id")
    private Long productId;

    private int quantity;

    protected Stock() {}

    public void decreaseOne() {
        if (quantity < 1) {
            throw new IllegalStateException("재고가 부족합니다.");
        }

        quantity--;
    }
}
```

트랜잭션 없이 주입받은 `stockService.reserveOne(42L)`을 호출하면, Spring은 메서드 본문에 들어가기 전에 `IllegalTransactionStateException`을 던집니다. 이 검사는 Spring 프록시를 거치는 호출에서 적용됩니다. 주문 흐름 밖에서 실수로 재고 차감만 호출하는 경우도 같은 규칙으로 잡을 수 있습니다. [Spring 트랜잭션 매니저 소스](https://github.com/spring-projects/spring-framework/blob/v7.0.10/spring-tx/src/main/java/org/springframework/transaction/support/AbstractPlatformTransactionManager.java#L348-L369) · [Spring 프록시 모드 문서](https://docs.spring.io/spring-framework/reference/7.0/data-access/transaction/declarative/annotations.html)

## 3. 재고가 1개일 때 두 주문의 실행 순서

주문 A가 먼저 락을 얻고 주문 B가 같은 재고 행을 조회하는 상황입니다. 격리 수준은 `READ COMMITTED`이며, B는 락 대기 시간 안에 진행할 수 있다고 가정합니다.

| 시점 | 주문 A | 주문 B |
| --- | --- | --- |
| 1. 재고 조회 | 락을 얻고 재고 `1`을 읽습니다. | 같은 행에 락을 요청하고 기다립니다. |
| 2. 재고 차감 | 재고를 `0`으로 바꾸고 `reserveOne()`에서 돌아옵니다. | A의 주문 트랜잭션이 열려 있어 계속 기다립니다. |
| 3. 주문 저장 및 커밋 | 주문을 저장하고 재고 변경과 함께 커밋합니다. DB가 락을 풉니다. | 락을 얻고 커밋된 재고 `0`을 읽습니다. |
| 4. 재고 확인 | 주문이 남습니다. | 재고 부족 예외가 발생해 주문이 저장되지 않습니다. |

A가 주문 저장 중 예외로 롤백하면 B는 기존 재고 `1`을 읽고 주문을 진행할 수 있습니다. 이 예제에서 `reserveOne()`의 반환 뒤에도 락이 유지되는 이유는 `MANDATORY`가 같은 주문 트랜잭션에 참여하기 때문입니다. 호출부가 더 바깥의 트랜잭션에 참여한다면 락은 그 트랜잭션이 끝날 때까지 유지됩니다.

## 4. H2에서 실제 락 대기 확인하기

상품 `42`의 재고를 `1`로 설정하고, 두 스레드에서 각각 `placeOrder(42L)`을 호출했습니다. 테스트에서는 A가 `reserveOne()`을 마치고 주문을 저장하는 시점에 잠시 대기하도록 했습니다. 주문 저장은 JPA와 같은 트랜잭션에 참여하는 JDBC 테스트 구현을 사용했습니다.

그 사이 B를 실행하자, H2의 `INFORMATION_SCHEMA.SESSIONS`에 B의 `SELECT … FOR UPDATE`와 차단 중인 A의 세션 ID(`BLOCKER_ID`)가 나타났습니다. 이 시점에 A의 재고 메서드는 이미 반환했고, 주문 트랜잭션은 아직 열려 있었습니다.

| 검증한 경우 | 확인한 결과 |
| --- | --- |
| A 커밋 | B가 락을 얻은 뒤 재고 부족 예외를 받았습니다. DB에는 A의 주문 1건과 재고 `0`이 남았습니다. |
| A 롤백 | B가 락을 얻은 뒤 주문을 완료했습니다. DB에는 B의 주문 1건과 재고 `0`이 남았습니다. |
| 트랜잭션 없이 재고 서비스 호출 | 락 조회 SQL이 실행되기 전에 `IllegalTransactionStateException`이 발생했습니다. |

*확인 환경은 Java 21, Spring Framework 7.0.10, Spring Data JPA 4.1.2, Hibernate 7.4.15.Final, 인메모리 H2 2.4.240입니다. 확인일은 2026년 12월 31일입니다.*

## 관련 글

- [DDD · 재고 수량 검증과 오류 응답](../domain-modeling/orders/study-stock-validation.md)
- [외부 API 호출을 Spring 트랜잭션에서 어떻게 분리할까?](spring-transaction-external-api.md)
- [포인터의 수명과 운영체제의 실행 제어](../../foundations/programming/memory-and-os.md)
