#### **요구사항**

실시간 채팅

#### **선택지**

- WebSocket
- SockJS + Stomp

#### **결정이유**

1. WebSocket은 지원하지 않는 브라우저도 존재함
2. SockJS + Stomp는 Browser ↔ Server간 짧은 지연시간을 갖고, 크로스 브라우징을 지원함