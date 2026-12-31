---
publish: true
title: "Spring Batch 청크의 커밋과 재시작 지점"
---

# Spring Batch 청크의 커밋과 재시작 지점

정산 작업을 한 건씩 전부 따로 커밋하면 왕복이 늘고, 전체를 한 번에 처리하면 실패 시 되돌릴 구간이 커집니다. 청크 방식은 항목을 읽고 변환한 뒤 일정 건수를 모아 쓰고 커밋합니다. [Spring Batch 청크 처리 문서](https://docs.spring.io/spring-batch/reference/step/chunk-oriented-processing.html)

재시작에서 중요한 것은 이전과 같은 `JobInstance`를 찾을 식별 `JobParameters`, 다음에 읽을 위치를 저장할 `ExecutionContext`, 재현 가능한 읽기 순서입니다. 실행 메타데이터를 보존하도록 JobRepository가 구성됐는지도 확인합니다.

청크 재처리 가능성까지 고려해 지급이나 정산 결과에는 업무상 유일 키를 둡니다. 테스트에서는 청크 사이와 청크 중간에 실패를 발생시키고, 다시 실행한 뒤 중복 행이 생기지 않았는지와 최종 합계가 맞는지를 대조합니다. 금액은 반올림 정책을 먼저 정하고 해당 정책을 테스트합니다. [멱등성](../../events/idempotency.md)

## 관련 글

- [정산 · 브랜치 통합 후 재고 테스트 복구](study-settlement-tests.md)
