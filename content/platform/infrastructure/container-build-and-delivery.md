---
publish: true
title: "Docker 이미지부터 CI/CD와 Kubernetes 배포까지"
---

# Docker 이미지부터 CI/CD와 Kubernetes 배포까지

Dockerfile은 실행 환경을 이미지로 만드는 방법이고, 컨테이너는 이미지를 실행한 인스턴스입니다. Compose에서는 여러 서비스를 파일로 선언하고, 앱과 DB처럼 서로 의존하는 구성 요소를 같은 환경에서 실행해 확인할 수 있습니다.

## 빌드와 배포를 나누기

1. PR 단계에서 테스트하고 실행 이미지나 JAR를 빌드합니다.
2. 배포 단계에서는 검증한 버전을 식별해 서버나 클러스터에 배치합니다.
3. 시작 로그, 상태 검사, 버전을 확인하고 문제가 생기면 이전 버전과 비교합니다.

GitHub Actions에서 이벤트가 워크플로를 시작하고, 잡과 스텝이 빌드·검증·배포를 구성합니다. [GitHub Actions의 구성 요소](https://docs.github.com/en/actions/get-started/understand-github-actions)

Kubernetes의 Deployment에는 원하는 복제본 수와 Pod 템플릿을 선언합니다. Service는 Pod가 교체되는 동안에도 호출 경로를 제공합니다. Compose에서 Kubernetes로 옮길 때는 이미지 태그, 환경 설정, 헬스 체크와 저장소를 명시적으로 대조합니다. [Kubernetes Deployment 문서](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

## 관련 글

- [Linux 셸에서 입출력과 실행 상태 읽기](shell-streams-and-operations.md)
- [클라우드의 책임 경계와 ECS 배포 구성](aws-and-ecs.md)
