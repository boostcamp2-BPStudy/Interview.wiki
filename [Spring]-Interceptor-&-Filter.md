# 핸들러인터셉터와 필터

![](https://github.com/boostcamp2-BPStudy/Interview/blob/master/img/interceptor.png)


핸들러 매핑 역할
1. URL과 요청정보로부터 컨트롤러 빈을 찾아주기
2. **핸들러 인터셉터 적용하기**

## 핸들러 인터셉터란?
DispatcherServlet이 컨트롤러를 호출하기 전과 후에 요청과 응답을 참고하거나 가공할 수 있는 일종의 필터

* HandlerInterceptor 인터페이스를 구현해서 만든다.

* `boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception` 
    * 컨트롤러가 호출되기 전에 실행  
    * 리턴값이 true면 핸들러실행체인의 다음 단계가 진행, false라면 작업중단하여 컨트롤러와 남은 인터셉터들은 실행되지 않는다.

* `void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, ModelAndView modelAndView) throws Exception` 
    * 컨트롤러가 실행하고 난 후에 호출  
    * ModelAndView 타입의 정보가 제공되어 컨트롤러의 작업결과를 참조하거나 조작할 수 있다.  
    * preHanlde이 false이 경우 실행되지 않는다.  

* `void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) throws Exception`  
    * 모든 뷰에서 최종 결과를 생성하는 일을 포함한 모든 작업이 다 완료된 후에 실행

* 핸들러 인터셉터는 기본적으로 핸들러 매핑단위로 등록된다.

## 필터란?
* `init()`
    * 필터 인스턴스 초기화
* `public void doFilter(ServletRequest request, ServletResponse response, ilterChain chain) throws IOException, ServletException {
    // 전처리
    chain.doFilter(request, response);
    // 후처리
}
    `
    * 전/후 처리
* `destroy()`
    * 필터 인스턴스종료

## 핸들러인터셉터와 서블릿필터
![](https://github.com/boostcamp2-BPStudy/Interview/blob/master/img/inter_filter.png)

* 핸들러인터셉터와 서블릿필터는 기능와 용도가 비슷하다.
* 서블릿필터
    * web.xml에 별도 등록해야 한다. 
    * 웹 어플리케이션으로 들어오는 모든 요청에 적용되는 장점이 있다. 
* 핸들러인터셉터
    * 적용대상이 DispatcherServlet의 특정 핸들러 매핑으로 제약된다.
    * 스프링의 빈으로 등록 가능
    * 컨트롤러 오브젝트에 적근 가능
    * ModelAndView와 같은 컨트롤러가 리턴하는 정보를 활용할 수 있다.
    * web.xml을 수정하지 않아도 된다.
