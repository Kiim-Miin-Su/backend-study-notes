---
aliases: ["jpa/transactions/spring-transaction-external-api"]
publish: true
title: "외부 API 호출을 Spring 트랜잭션에서 어떻게 분리할까?"
description: "배송비 조회 예제로 외부 HTTP 호출과 DB 트랜잭션의 경계를 분리하는 방법."
tags: ["Spring", "JPA", "트랜잭션"]
---

배송비를 갱신하려면 배송사 API에서 요금을 조회하고, 응답을 주문에 저장해야 합니다. 주문을 먼저 조회한 뒤 같은 `@Transactional` 메서드에서 배송사 응답을 기다리면, 이미 빌린 DB 커넥션을 트랜잭션이 끝날 때까지 점유할 수 있습니다. 응답이 늦어지는 요청이 겹치면 다른 요청도 풀에서 커넥션이 반환되기를 기다리게 됩니다.

이 글에서는 같은 배송비 갱신을 `TransactionTemplate`의 콜백과 별도 `@Transactional` 서비스로 구현합니다. 두 예제 모두 주문 ID로 배송비를 조회할 수 있는 동기 API와 Spring Data JPA를 가정합니다. 코드에는 서비스 동작에 필요한 부분을 담았고, import와 일부 생성자, 엔티티 매핑, HTTP 클라이언트 구현은 생략했습니다.

## 1. 배송사 응답을 기다리는 동안 커넥션은 어디에 있을까?

`OrderShippingServiceBefore.updateShippingFee()`에서 `@Transactional`의 범위는 메서드 전체입니다. `findById()`로 주문을 읽으면서 커넥션을 확보한 상태로 `fetchFee()`에 진입합니다.

```java
@Service
public class OrderShippingServiceBefore {
    private final OrderRepository orderRepository;
    private final ShippingClient shippingClient;

    @Transactional
    public BigDecimal updateShippingFee(Long orderId) {
        Order order = orderRepository.findById(orderId).orElseThrow();
        BigDecimal fee = shippingClient.fetchFee(orderId);
        order.changeShippingFee(fee);
        return fee;
    }
}
```

커넥션을 빌리는 시점은 트랜잭션 매니저와 JPA 설정에 따라 달라질 수 있습니다. 여기서 비교할 지점은 DB 조회를 마친 뒤 배송비 응답을 기다리는 동안에도 커넥션을 풀에 돌려주지 않는다는 점입니다.

## 2. `TransactionTemplate`으로 DB 작업만 묶기

`TransactionTemplate`은 `execute()`에 전달한 콜백을 트랜잭션 안에서 실행합니다. 먼저 `fetchFee()`로 배송비를 가져오고, 주문 조회와 배송비 변경을 콜백에 넣습니다. 상위 트랜잭션이 없다면 `execute()`가 새 트랜잭션을 시작합니다. 콜백이 정상적으로 끝나면 커밋하고 결과를 반환하며, `RuntimeException`이 콜백 밖으로 전파되면 롤백합니다. [Spring의 프로그램 방식 트랜잭션 문서](https://docs.spring.io/spring-framework/reference/7.0/data-access/transaction/programmatic.html)

```java
@Service
public class OrderShippingWithTemplate {
    private final OrderRepository orderRepository;
    private final ShippingClient shippingClient;
    private final TransactionTemplate transactionTemplate;

    public OrderShippingWithTemplate(
            OrderRepository orderRepository,
            ShippingClient shippingClient,
            PlatformTransactionManager transactionManager) {
        this.orderRepository = orderRepository;
        this.shippingClient = shippingClient;
        this.transactionTemplate = new TransactionTemplate(transactionManager);
    }

    public BigDecimal updateShippingFee(Long orderId) {
        BigDecimal fee = shippingClient.fetchFee(orderId);

        return transactionTemplate.execute(status -> {
            Order order = orderRepository.findById(orderId).orElseThrow();
            order.changeShippingFee(fee);
            return fee;
        });
    }
}
```

`status -> { ... }`의 타입은 `TransactionCallback<BigDecimal>`입니다. Spring이 `TransactionStatus`를 넘겨주므로, 콜백 안에서 예외를 처리하면서도 롤백이 필요할 때는 `status.setRollbackOnly()`로 표시할 수 있습니다. 예제에서 조회한 `Order`는 JPA가 관리하는 엔티티입니다. `changeShippingFee()`로 필드를 바꾸면 JPA가 커밋 과정에서 변경을 반영합니다. [Spring `TransactionCallback` API](https://docs.spring.io/spring-framework/docs/7.0.10/javadoc-api/org/springframework/transaction/support/TransactionCallback.html)

### `Supplier<T>`는 어디에서 쓰일까?

`Supplier<T>`는 인자 없이 `get()`을 호출하면 결과 `T`를 돌려주는 자바 함수형 인터페이스입니다. `TransactionTemplate.execute()`가 받는 타입은 `TransactionCallback<T>`입니다. 호출부에 `TransactionStatus`가 필요 없다면, 아래처럼 `Supplier<T>`를 받아 콜백으로 연결하는 헬퍼를 만들 수 있습니다. [Java 21 `Supplier` API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/Supplier.html)

```java
public class TransactionRunner {
    private final TransactionTemplate transactionTemplate;

    public TransactionRunner(PlatformTransactionManager transactionManager) {
        this.transactionTemplate = new TransactionTemplate(transactionManager);
    }

    public <T> T inTransaction(Supplier<T> work) {
        return transactionTemplate.execute(status -> work.get());
    }
}
```

호출부에서 `runner.inTransaction(() -> orderRepository.existsById(orderId))`처럼 람다를 넘기면 `existsById()`는 `work.get()`이 실행되는 시점에 호출됩니다. 위 구현에서는 `execute()`가 트랜잭션 컨텍스트를 마련한 뒤 같은 스레드에서 이 작업을 실행합니다.

## 3. DB 작업을 별도 `@Transactional` 서비스로 옮기기

`OrderShippingService`가 배송비를 조회하고, `OrderShippingWriter`가 주문 조회와 변경을 담당합니다. 두 클래스는 각각 Spring 빈으로 등록합니다.

```java
@Service
public class OrderShippingService {
    private final ShippingClient shippingClient;
    private final OrderShippingWriter writer;

    public BigDecimal updateShippingFee(Long orderId) {
        BigDecimal fee = shippingClient.fetchFee(orderId);
        writer.updateFee(orderId, fee);
        return fee;
    }
}

@Service
public class OrderShippingWriter {
    private final OrderRepository orderRepository;

    @Transactional
    public void updateFee(Long orderId, BigDecimal fee) {
        Order order = orderRepository.findById(orderId).orElseThrow();
        order.changeShippingFee(fee);
    }
}
```

`writer.updateFee()`를 호출하면 Spring 프록시가 메서드 진입과 종료를 감싸고 트랜잭션을 관리합니다. 기본 프록시 모드에서 같은 클래스 안의 `this.updateFee()`는 이 프록시를 거치지 않으므로, 호출 대상 메서드의 `@Transactional`이 적용되지 않습니다. [Spring의 `@Transactional` 문서](https://docs.spring.io/spring-framework/reference/7.0/data-access/transaction/declarative/annotations.html)

한 메서드에서 외부 호출과 DB 작업을 순서대로 읽으면서 트랜잭션 범위를 바로 확인하려면 `TransactionTemplate`이 편합니다. 주문의 DB 갱신을 여러 흐름에서 호출하거나 해당 작업을 독립된 책임으로 두려면 별도 빈의 `@Transactional` 메서드가 자연스럽습니다.

## 4. 호출하는 쪽에도 트랜잭션이 있는지 확인하기

두 예제 모두 호출 시점에 상위 트랜잭션이 없어야 배송비 조회가 트랜잭션 밖에서 실행됩니다. 상위 서비스가 이미 트랜잭션을 열었다면 `fetchFee()`도 그 트랜잭션이 열린 상태에서 실행됩니다. 이후 `execute()`의 콜백이나 `writer.updateFee()`는 기본 전파 방식인 `REQUIRED`에 따라 기존 트랜잭션에 참여합니다. [Spring의 트랜잭션 전파 문서](https://docs.spring.io/spring-framework/reference/7.0/data-access/transaction/declarative/tx-propagation.html)

예제에서는 주문 ID만으로 배송비를 조회하므로 HTTP 호출을 앞으로 옮겼습니다. 배송 API에 주문의 우편번호가 필요하거나, 주문이 존재할 때만 API를 호출해야 한다면 순서를 `짧은 DB 조회 → 외부 API 호출 → 짧은 DB 갱신`으로 나눌 수 있습니다. 첫 트랜잭션에서 필요한 값을 꺼내고, 마지막 트랜잭션에서 주문을 다시 조회해 배송비의 기준이 된 값이 여전히 유효한지 확인합니다.

## 5. 배송비를 조회하는 시점의 커넥션 확인하기

주문 ID를 `1`, 기존 배송비를 `0`원으로 두고 세 방식을 각각 실행했습니다. 배송사 응답은 `3,500`원을 반환하는 스텁으로 대체했습니다. `fetchFee()`에 진입하는 시점에 `TransactionSynchronizationManager.isActualTransactionActive()`와 HikariCP의 `getActiveConnections()`를 읽고, 메서드가 끝난 뒤 DB를 다시 조회했습니다.

| 방식 | 배송비 조회 시 트랜잭션 | 배송비 조회 시 점유 커넥션 | DB에 저장된 배송비 |
| --- | --- | ---: | ---: |
| 메서드 전체에 `@Transactional` 적용 | 활성 | 1개 | 3,500원 |
| `TransactionTemplate`으로 DB 작업만 실행 | 비활성 | 0개 | 3,500원 |
| 별도 `@Transactional` 빈에서 DB 작업 실행 | 비활성 | 0개 | 3,500원 |

상위 트랜잭션에서 DB를 먼저 읽고 두 분리 방식을 호출하자, `fetchFee()`에서 두 경우 모두 활성 트랜잭션과 점유 커넥션 1개가 관찰됐습니다. 상위 트랜잭션을 롤백하니 배송비도 호출 전 값으로 유지됐습니다. 프로젝트에서도 같은 지점을 확인하려면 테스트 메서드에 `@Transactional`이 붙어 있는지 먼저 살펴보세요. 테스트가 연 트랜잭션도 상위 트랜잭션입니다.

*확인 환경은 Java 21, Spring Framework 7.0.10, Hibernate 7.4.15.Final, HikariCP 7.0.2, 인메모리 H2 2.4.240입니다. 확인일은 2026년 12월 30일입니다.*

## 관련 글

- [Spring에서 PATCH의 필드 생략과 null을 어떻게 구분할까?](../../web/interfaces/spring-patch-field-presence.md)
- [재고가 1개일 때 두 주문이 들어오면? JPA 비관적 락과 MANDATORY](jpa-pessimistic-lock-mandatory.md)
- [Spring Data JPA · Persistable의 isNew()와 getId()](../persistence/jpa-persistable.md)
- [동기 호출의 타임아웃과 재시도 판단](../distributed-systems/resilience/synchronous-call-failures.md)
