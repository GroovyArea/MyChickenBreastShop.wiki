# Version 1.2 (2022.05.10~)

# 수정 목록

## domain 

- 기존 : VO만 존재
  - 계층간 데이터 이동을 위한 객체가 필요함

- 수정 : DTO 추가
  - Client - Controller - Service 계층 이동 시 DTO 사용
  - Service - mapper 이동 시 VO로 매핑하여 사용

## 암호화 

- 기존 : encrypt 클래스
  - 클래스를 Util 패키지에 만들어 사용

- 수정 : Salt sha-256
  - SHA-256 암호화 알고리즘과 salt를 이용해 암호화

## 로그인  

- 기존 : 세션 이용
  - Session에 로그인 DTO를 저장

- 수정 : jwt 이용?
  - 고민중..
  - 서버 확장성 이슈 

## Restful api 

- 기존 : 상태 코드 + 응답 내용

- 수정 : rest형식에 맞는 형태로 응답 예정