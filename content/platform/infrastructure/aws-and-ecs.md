---
publish: true
title: "클라우드의 책임 경계와 ECS 배포 구성"
---

# 클라우드의 책임 경계와 ECS 배포 구성

클라우드에서는 자원을 필요에 따라 만들고 지울 수 있지만, 운영 책임은 서비스별로 달라집니다. 애플리케이션 권한, 데이터 보호, 백업 정책 등 고객 쪽에서 맡는 영역을 서비스별로 확인합니다.

| ECS 요소 | 역할 |
| --- | --- |
| 태스크 정의 | 이미지, CPU·메모리, 포트, 로그 같은 실행 조건 |
| 태스크 | 정의를 바탕으로 실행한 컨테이너 묶음 |
| 서비스 | 목표 태스크 수를 유지하고 교체나 로드 밸런서 연결을 담당 |
| 클러스터 | 태스크와 서비스를 구성하는 논리적 경계 |

Spring Boot 앱을 배포할 때는 이미지 업로드, 태스크 실행, 로드 밸런서 대상 등록을 구분해 확인합니다. 이미지를 가져오거나 로그를 보내는 데 필요한 ECS의 권한은 태스크 실행 역할에 둡니다. 앱이 S3 같은 AWS 서비스에 접근하는 권한은 태스크 역할에 둡니다. [ECS 태스크 역할](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html) · [ECS 태스크 실행 역할](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html)

배포 뒤에는 앱이 시작됐는지, 로드 밸런서의 상태 검사가 통과했는지, 목표 태스크 수와 실행 수가 같은지 차례로 대조합니다.

## 관련 글

- [Docker 이미지부터 CI/CD와 Kubernetes 배포까지](container-build-and-delivery.md)
- [모델 변경과 LLM 서비스 운영에서 추적할 것](../../data-ai/llm/model-lifecycle-and-llm-operations.md)
