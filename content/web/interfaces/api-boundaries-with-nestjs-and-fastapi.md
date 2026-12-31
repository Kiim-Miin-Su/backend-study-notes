---
publish: true
title: "NestJS와 FastAPI에서 API 경계 나누기"
---

# NestJS와 FastAPI에서 API 경계 나누기

HTTP 요청을 해석하고 검증하는 부분, 업무 기능을 수행하는 부분, 외부 시스템을 호출하는 부분은 서로 다른 이유로 바뀝니다. 프레임워크가 달라도 이 경계는 유지할 수 있습니다.

| 역할 | NestJS 예시 | FastAPI 예시 |
| --- | --- | --- |
| 진입점 | 모듈과 컨트롤러 | 애플리케이션과 라우터 |
| 입력 계약 | DTO와 ValidationPipe | Pydantic 모델 |
| 외부 의존성 | 프로바이더와 모듈 | `Depends`로 넘기는 의존성 |

NestJS에서 사용자와 게시판의 컨트롤러·서비스·DTO는 각 기능 모듈 안에 둘 수 있습니다. 메일이나 저장소처럼 여러 기능에서 쓰는 구현은 인프라 모듈에 모아 교체 범위를 좁힙니다.

별도 Python API를 둘 때는 Python 라이브러리나 모델 추론처럼 그 서비스가 소유할 기능부터 정합니다. 예를 들어 상품 분류만 담당한다면 텍스트를 받아 분류와 신뢰도를 돌려주는 출력 모델을 정의하고, 호출자는 타임아웃과 오류 응답을 검증합니다. 동기 I/O나 CPU 작업의 실행 방식도 실제 처리 시간에 맞게 정합니다.

## 관련 글

- [Figma 화면 상태에서 React 폼으로 옮기기](react-forms-and-figma-frames.md)
- [HTTP 응답 상태와 이용권 만료 시각 정하기](rest-response-and-rental-lifetime.md)
