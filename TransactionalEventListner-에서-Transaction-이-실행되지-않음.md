#### **문제상황과 요구사항**

- MainService 에서 TransactionalEventListner 로 뱃지 생성 Transaction 이 실행되지 않음

#### **문제 원인 분석**

- 논리 트랜잭션은 다르지만 물리 트랜잭션이 같아서 생기는 문제

#### **결정 내용**

- Transacional(Transactional.TxType.REQUIRES_NEW) 옵션을 사용해 물리 트랜잭션을 분리