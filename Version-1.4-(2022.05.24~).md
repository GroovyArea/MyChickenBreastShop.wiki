# Version 1.4 (2022.05.24 ~ )

# 수정 목록

### SQL select

- 기존 : 트랜잭션 애노테이션 미사용

- 수정 : select 시 @Transactional(readOnly = true) 설정

### for문 중첩

- 기존 : for문을 이용

- 수정 : Stream 이용


# 추가 목록

### 장바구니

  - 쟝바구니를 cookie로 구현
  - json parsing (object mapper 이용)

### 권한 처리

  - 인터셉터 : 인증
  - 애노테이션 : 인가 
  - 토큰 검증 및 애노테이션 검증 처리


# 예정 목록

### 주문 처리

- kakao pay demo 이용
  - 결제 정보를 url로 요청

### 회원 가입 시 이메일 인증

- api 이용
  - 문자가 오는 시간에 대해 고민할 것
  - 메일 서버 이슈 서비스에 영향이 안 가게 고민
