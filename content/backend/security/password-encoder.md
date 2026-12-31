---
aliases: ["obsidian/password-encoder", "spring-security/password-encoder"]
publish: true
title: "인코더를 바꿔도 회원 서비스의 흐름을 유지하려면?"
description: "회원 유스케이스의 인코더 인터페이스와 Spring Security 구현 연결"
tags: ["Spring Security", "DDD"]
---

회원 가입에서는 비밀번호를 저장 가능한 형태로 바꾸고, 로그인에서는 입력값을 저장된 값과 비교합니다. 실습에서는 회원 서비스가 `UserPasswordEncoder`의 두 동작을 호출하게 두고, 인프라 계층에서 그 동작을 Spring Security의 `PasswordEncoder`에 위임했습니다.

| 호출 위치 | 인터페이스에 요청하는 작업 |
| --- | --- |
| 회원 가입 | `encode(rawPassword)`로 저장할 값을 만듭니다. |
| 로그인 | `matches(rawPassword, storedPassword)`로 입력을 검증합니다. |

## 브랜치에서 구현체까지 따라가기

회원 보안 설정을 추가한 커밋에는 `BCryptPasswordEncoder`를 등록하는 빈이 있습니다. 인코더 이름이나 커밋 제목만으로 적용된 구현을 확정하기보다, 해당 시점의 빈과 회원 서비스의 주입 타입을 함께 확인하는 편이 정확합니다. 후속 브랜치의 서비스는 다른 이름의 인터페이스를 사용하므로 브랜치를 바꿔 확인할 때는 타입과 구현체를 다시 대조합니다.

적용을 검증할 때는 합성 테스트 계정을 사용하고, 같은 인코더가 만든 값에 대해 올바른 입력과 다른 입력의 결과를 각각 확인합니다. 기존 계정의 저장 형식 전환은 이 실습에서 검증한 범위 밖입니다. [Spring Security 비밀번호 저장 문서](https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html)

## 관련 글

- [Spring Security · 회원 서비스와 비밀번호 인코더 연결](study-password-encoder.md)
- [의존성 역전 원칙 (DIP)](../../foundations/programming/dip.md)
