#### **요구사항**

JWT Custom 예외처리

#### **선택지**

- AccessDeniedHandler + AuthenticationEntryPoint
- ControllerAdvice
- HandlerExceptionResolver

#### **결정이유**

1. AccessDeniedHandler와 AuthenticationEntryPoint는 Custom 예외처리가 적용되지 않음
2. ControllerAdvice는 Spring Security가 WebContext(Filter/Interceptor) 단에서 움직이기 때문에 적용되지 않음
3. HandlerExceptionResolver로 AccessDeniedHandler와 AuthenticationEntryPoint에 Mapping하여 ControllerAdvice로 Custom 예외 처리 진행