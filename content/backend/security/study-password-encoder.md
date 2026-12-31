---
aliases: ["obsidian/study-password-encoder", "spring-security/study-password-encoder"]
publish: true
title: "Spring Security · 회원 서비스와 비밀번호 인코더 연결"
tags: ["공부 기록"]
date: "2026-12-29"
---

## 원문

## 내 기록

### 오늘의 질문

> [!question] 무엇이 궁금했나
> 

### 내가 이해한 내용

> [!abstract] 내 말로 두세 문장
> 

### 직접 해 본 것과 결과

> [!example] 해 본 것과 나온 결과
> 

### 아직 설명하기 어려운 부분

> [!warning] 막힌 곳
> 

### 다음에 확인할 문제

- [ ] 

## 참조

- STUDIES [의존성 역전 원칙 (DIP)](../../foundations/programming/dip.md)

## AI 제안

> [!abstract] 커밋으로 복습하기
> `f397b17`에서는 `UserService`가 `UserPasswordEncoder` 인터페이스를 호출하고 인프라 구현이 Spring Security에 위임합니다. 같은 커밋의 빈은 `BCryptPasswordEncoder`를 등록합니다. 앞선 리팩터링 커밋과 후속 브랜치는 구현이 달라, 실제 사용 알고리즘은 각 시점의 빈과 주입 대상을 함께 확인해야 합니다.
>
> **커밋 근거** · f397b17 · 4661b12

## 관련 글

- [서비스 경계에서 인증 정보와 접근 권한 확인하기](service-identity-and-authorization.md)
- [인코더를 바꿔도 회원 서비스의 흐름을 유지하려면?](password-encoder.md)
