#### **요구사항**

이미지 리사이징 / 크기 변환

#### **선택지**

- Marvin
- ImgScalr

#### **결정이유**

1. Marvin 은 이미지 편집 기능을 지원하나, ImgScalr 대비 속도가 느림(1920*1920 → 200*200 벤치마킹 결과, Marvin - 361ms, ImgScalr - 143ms, 출처 - (https://www.baeldung.com/java-resize-image)
2. 현재 프로젝트에 이미지 편집 기능이 필요하지 않으므로 속도가 더 우수한 ImgScalr 사용