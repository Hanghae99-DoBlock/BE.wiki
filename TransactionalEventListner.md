#### **요구사항**

유저 활동에 따라 자동으로 뱃지 생성

#### **선택지**

- ServiceDI
- AOP
- EventListner
- TransactionalEventListner

#### **결정이유**

1. ServiceDI 시 MainService (피드 / 팔로우 / 댓글 등) 과 관심사가 다름에도 의존성이 주입됨
2. AOP 는 Transaction 이 적용되지 않음
3. EventListner 는 MainService Transaction 이 실패해도 작동
4. MainService Transaction 성공시에만 작동하는 TransactionalEventListner 구현