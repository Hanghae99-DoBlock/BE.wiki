#### **문제상황과 요구사항**

- ImageScalr 사용하여 사진 업데이트 시 사이즈 변환된 File 이 S3 에 정상 업데이트 되나, 프로젝트 패키지에 추가로 저장됨

#### **문제 원인 분석**

- ImageScalr 를 사용하는 Method 의 반환 타입이 File 임
- MultipartFile 을 File 로 변환 시 File 로 만들어 임시 디렉토리에 파일을 저장함

#### **결정 내용**

- BufferImage → File 로 변경했던 것을 ObjectMetaData / ByteArrayInputStream 화