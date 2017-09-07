# Handler Interceptor

핸들러 매핑 역할
1. URL과 요청정보로부터 컨트롤러 빈을 찾아주기
2. **핸들러 인터셉터 적용하기**

## 핸들러 인터셉터란?
DispatcherServlet이 컨트롤러를 호출하기 전과 후에 요청과 응답을 참고하거나 가공할 수 있는 일종의 필터

* HandlerInterceptor 인터페이스를 구현해서 만든다.
* `boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception`

* `void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, ModelAndView modelAndView) throws Exception`

* `void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) throws Exception` 