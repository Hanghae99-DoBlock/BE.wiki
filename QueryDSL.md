#### **요구사항**

검색 기능

#### **선택지**

- Native Query
- QueryDSL
- ElasticSearch
- B-Tree / B+Tree

#### **결정이유**

1. Native Query 의 경우 구현이 단순하지만 복잡한 쿼리문은 다루지 못함
2. ElasticSearch 는 프로젝트 규모와 맞지 않음
3. B-Tree / B+Tree 는 성능이 매우 좋으나 구현이 어려움
4. QueryDSL 은 구현이 비교적 쉽고 레퍼런스가 많음