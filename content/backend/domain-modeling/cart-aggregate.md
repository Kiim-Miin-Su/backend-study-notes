---
aliases: ["ddd/cart-aggregate", "ddd/aggregate/cart-aggregate"]
publish: true
title: "장바구니 항목은 누가 바꿔야 할까요?"
description: "Cart에서 수량을 검증하고 삭제 후 양방향 참조를 정리하는 방법"
tags: ["DDD", "Java"]
---

같은 상품을 장바구니에 두 번 담으면 항목 한 줄의 수량이 늘어야 합니다. 반대로 마지막 항목을 삭제하면 장바구니 목록과 삭제된 항목의 참조가 함께 정리돼야 합니다. 실습에서는 이 변경을 `Cart`의 메서드를 거치게 했습니다.

## 1. 추가와 삭제를 장바구니 메서드로 모으기

`Cart.addItem(productId, quantity)`는 0 이하 수량을 거부합니다. 등록된 상품 ID가 있으면 그 항목의 수량을 늘리고, 새 상품이면 `CartItem`을 만들어 장바구니를 연결한 뒤 목록에 추가합니다. 상품을 찾는 조건은 `CartItem.hasProduct`에서 확인합니다.

`Cart.removeItem(productId)`는 목록에서 항목을 제거한 뒤 제거된 항목의 `cart` 참조를 비웁니다. `clear()`는 모든 항목의 참조를 비우고 목록을 비웁니다. 아래는 삭제 순서를 드러내도록 줄인 예시입니다.

```java
class Cart {
    public void removeItem(Long productId) {
        CartItem item = findItem(productId).orElseThrow(IllegalArgumentException::new);
        items.remove(item);
        item.assignCart(null);
    }
}
```

## 2. 삭제 전 항목을 테스트에서 잡아 두기

| 입력 | 확인할 결과 |
| --- | --- |
| 같은 상품을 수량 2, 3으로 두 번 추가 | 항목 한 줄, 수량 5 |
| 수량 0 또는 음수로 추가 | 예외 발생 |
| 항목을 조회해 보관한 뒤 삭제 | 목록에서 사라지고, 보관한 항목의 `cart`도 비워짐 |

마지막 케이스는 목록의 크기만 확인하면 놓칩니다. 데이터베이스 행까지 확인하려면 영속성 컨텍스트를 플러시한 뒤 다시 조회하는 테스트가 필요합니다.

다음 글에서는 결제 상태를 바꾸는 규칙을 엔티티 내부에 두는 이유를 살펴봅니다. [결제 상태 전이](payment-state.md)

## 관련 글

- [DDD · 애그리거트](ddd-aggregate.md)
- [DDD · 애그리거트 실습 · 주문 총액 불변식](ddd-aggregate-practice.md)
