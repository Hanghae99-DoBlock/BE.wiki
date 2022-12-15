#### **요구사항**

RefreshToken 저장

#### **선택지**

- MySQL
- RedisTemplate
- RedisRepository

#### **결정이유**

1. MySQL 사용 시 RefreshToken 만료 시간 지정이 불가함
2. 단순 String 저장이므로 RedisTemplate 을 사용할 필요가 없음
3. 설정이 단순한 RedisRepository 사용