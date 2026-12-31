---
aliases: ["obsidian/config-native", "msa/config/config-native"]
publish: true
title: "Config Server에서 로컬 설정을 읽으려면?"
description: "Config Server의 native 백엔드와 클라이언트 요청을 나눠 확인하기"
tags: ["MSA", "Spring Cloud"]
---

여러 서비스를 로컬에서 띄울 때 설정 저장소 접근 문제가 생기면, 먼저 Config Server가 어떤 백엔드에서 파일을 읽는지 확인합니다. 실습의 한 브랜치에서는 Config Server에 `native` 프로필을 설정하고 로컬 설정 디렉터리를 지정했습니다.

## 서버 설정과 요청 주소 확인하기

아래는 실습 설정의 구조를 예시 경로로 옮긴 것입니다.

```yaml
spring:
  profiles:
    active: native
  cloud:
    config:
      server:
        native:
          search-locations: file:/path/to/config/
```

1. Config Server를 띄운 환경 안에서 해당 경로와 설정 파일을 읽을 수 있는지 확인합니다.
2. Config Server의 `/{application}/{profile}` 엔드포인트를 확인해 원하는 파일의 설정이 응답에 포함되는지 점검합니다.
3. 클라이언트의 `spring.application.name`과 활성 프로필을 대조합니다. Gateway가 사용할 최종 서비스 ID와 경로는 실제 클라이언트 설정에서 확인합니다.

해당 실습 커밋은 서버의 설정 저장소를 바꿨습니다. 클라이언트가 설정을 받는 HTTP 경로는 별개로 검증해야 합니다. [Spring Cloud Config 파일 시스템 백엔드](https://docs.spring.io/spring-cloud-config/reference/server/environment-repository/file-system-backend.html) · [Gateway 라우팅](../gateway-routing.md)

## 관련 글

- [MSA · Config Server의 파일 기반 설정](study-config-server.md)
- [공통 상수와 운영 설정을 나누는 기준](shared-constants-and-runtime-config.md)
