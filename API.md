API 명세서

**유저 가입 흐름**

### email 확인 ###

URL: /auth/email-check?email=email (향후 uuid=uuid 추가)

이메일을 통해 가입 여부 확인
- 미가입 : 이메일 도메인으로 부터 서비스 대학교 확인
- 가입 : User 필드에서 Status 를 PENDING 으로 수정



### 인증코드 발송 ###

URL: /auth/gen-auth-key?email=email

이메일주소를 키로 가입 인증 코드 발송(이메일은 추후 작업 필요)

인증 코드 정보는 Flask 자체 Memcache 에 저장


### 인증코드 확인 ###

URL: /auth/confirm-auth-key?email=email&authcode=authcode (향후 uuid=uuid 추가)

Memcache에 저장된 인증코드와 이메일로부터 발송된 코드를 비교한후 가입상태를 CONFIRM으로 바꿈

- 미가입 : 유저 등록
- 가입 : 가입상태만 변경

### 유저 등록 ###

URL: /auth/registration?email=email&authcode=authcode

최종 유저 등록 작업. 이 과정을 통해서 User의 Status 정보가 USE로 바뀌게 됨

### 토큰 발급 ###
URL: /auth/toeken (BASIC Auth 사용됨)

토큰 발급 작업. 토큰은 발급된 이후 최초에 한번만 발급됨