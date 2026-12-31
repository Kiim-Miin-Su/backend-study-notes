---
publish: true
title: "RAG에서 근거 확인과 스트리밍 나누기"
---

# RAG에서 근거 확인과 스트리밍 나누기

RAG가 답을 만들기까지는 검색, 컨텍스트 구성, 생성이 순서대로 진행됩니다. 답이 부정확하면 먼저 질문과 맞는 문서가 검색됐는지 보고, 검색은 맞았는데 답이 다르면 컨텍스트와 모델 출력을 대조합니다.

## 근거가 있는 응답 검사

검색 결과에 식별자를 붙이고 응답이 그 식별자를 참조하도록 만들 수 있습니다. 식별자가 검색 결과 안에 있는지 확인하고, 인용한 필드나 설명도 실제 문서와 일치하는지 따로 검사합니다. Spring AI의 구조화된 출력으로 자바 record 같은 타입에 매핑할 때는 파싱 실패와 스키마를 충족한 오답을 구분합니다. [Spring AI Structured Output 문서](https://docs.spring.io/spring-ai/reference/api/structured-output-converter.html)

## 긴 응답 전송

SSE로 응답 조각을 보내면 첫 조각과 최종 응답까지의 시간을 따로 관찰할 수 있습니다. 중간 연결 해제, 전송 제한 시간, 클라이언트 종료 뒤의 호출 취소를 함께 확인합니다. 스트리밍 경로에 블로킹 호출이 남아 있으면 스레드 점유도 따로 측정합니다.

## 관련 글

- [AI 활용](ai-usage.md)
- [모델 변경과 LLM 서비스 운영에서 추적할 것](model-lifecycle-and-llm-operations.md)
- [검색 색인 누락을 백필로 보완하는 흐름](../search/indexing-and-backfill.md)
