#서버 관련 필요한 지식
#naver_intern

* circuit breaker 
* back pressure
	* debounce 
	* throttling
	* request를 버리거나 처리하는것

[공부 링크](http://eyeahs.github.io/rxjava/blog/2016/10/11/rxjava-wiki-backpressure/)


* MSA
	* 
* [분산시스템에 대한 설명](http://d2.naver.com/helloworld/206816)
* [파일 분산 시스템](http://d2.naver.com/helloworld/258077)
	* NFS와 CIFS
	* HDFS
* UUID
---
# Circuit Breaker
#naver_intern
### 배경
* request요청시 실패가 발생 할 수 있음
* 하나의 페이지에는 여러개의 서비스 모듈이 있음
* 하나의 서비스 모듈 때문에 전체 서비스가 응답을 주지 못하고 멈추는 현상이 발생
	* 단순 실패일경우 재요청을 하면 되지만 서비스 서버에 장애가 발생한 경우 연속적인 실패가 발생하고 이는 전체 시스템에 영향을 미치게 됨
	* 응답없는 서버에 많은 request 묶여있다면  중요 자원이 바닥 나서 여러 시스템에 걸쳐 연쇄 실패가 발생 할 가능성이 높아짐
> Michael Nygard가 제안한 연쇄 Fail을 방지할 수 있는 Circuit Breaker pattern

### 기본 개념
> 실패를 모니터링을 하는 circuit breaker object에 protected call을 wrapping
> netfilx의 Hystrix는 thread pool limit을 사용하여 circuit breaker pattern을 구현
*  실패가 특정 임계치(특정 횟수, 시간초과)에 다다르면, circuit breaker가 trip되고 뒤에 추가로 발생하는 circuit breaker을 호출하는 모든 call들은 protected call이 전혀 이루어 지지않고 에러를 리턴
* 일반적으로 circuit breaker가 trip되면 해당 서비스 서버에 장애가 발생한 것

### 서버 장애
> 요청이 많아 접근이 불가능 하거나 서비스 서버가 down(문제 발생)으로 정상적으로 동작하지 않는 상태
1. 서버의 지연 혹은 과부하상황
	* 소프트웨어의 버그
	* 과도한 트래픽부하
	* 장비문제, 설정실수등
2. 네트워크에서 문제
	* DDOS같은 악의성 트래픽
	* 네트워크를 구성하는 데에 실수
	* 대역폭의 초과
	* 케이블의 절단 또는 DNS나 전기적인 문제등

*해결방안*
> Resiliency Patterns
> Timeout (시간만료)
> Circuit Breaker (차단기)
> Bulkheads (칸막이 벽)
> Load Shedding (부하분배, 부하제한)
> Fail Fast (빠른 실패)
> Handshaking (상호동의)
> Graceful Degradation (점진적 기능저하)
> Asynchronous Calls  (비동기 호출)
* Tomcat 유저스레드에서 외부자원 실행 스레드를 분리
	* Bulkheads,Timeout
* Queueing 을 하지 않고 더이상 서버에 요청을 하지 않는다.
	* Circuit Breaker, Fail Fast, Load Shedding
* Fallback제공
	* 안전한 Failover (in fallback thread)

첨부링크
> [서킷브레이커 기초](http://egloos.zum.com/pulgrims/v/3047353)
> [왜 서킷브레이커인가?](http://blog.naver.com/PostView.nhn?blogId=2feelus&logNo=220961690634&parentCategoryNo=&categoryNo=28&viewDate=&isShowPopularPosts=false&from=postView)
> [스프링-서킷브레이커](https://spring.io/guides/gs/circuit-breaker/)

---

# UUID (Universally Unique Identifier : 유일 무이한 식별 번호)
#naver_intern
> UUID는 16-byte(128bit) 숫자 (최대 갯수는 2^128  또는  약 3.4 × 10^38)
> Version 1 (MAC address + date time)
> Version 2 (DCE Security)
> Version 3 (MD5 hash + namespace)
> Version 4 (Random)
> Version 5 (SHA-1 hash + namespace)
> 주로사용 되는 version : 1, 4, 5

*  version 1 (MAC address)  :  기기의 MAC 어드레스와 시간 정보를 가지고 UUID를 생성, 어느 기기가 언제 UUID를 생성시켰는지의 정보가 남기 때문에 보안적인 문제
* version 2(DCE) : version 1의 timestamp값의 일부를 POSIX uid로 대체해서 생성
 거의 사용하지 않는다. 
* version 3 (MD5 hash) : URL로 부터 MD5를 이용해서 생성
* version 4 (Random)  : Random Number를 이용해서 생성
* version 5 (SHA-1 hash) : SHA-1 hashing을 이용해서 생성, version 3의 MD5단점을 보안한 SHA-1을 사용

file을 요청하는 url로 uuid를 생성해야 함
### uuid 혹은 고유값을 만들기 위한 조건
> 중복 없는 유일한 값
> 만들기 간편해야함
> 짧을 수록 좋음
> 분산 환경에서도 빠르게 고유한 값을 만들 수 있어야함

---

# 분산 파일 시스템
> [NAVER D2 파일분산시스템](http://d2.naver.com/helloworld/258077)
#naver_intern

### NFS & CIFS
> POSIX(Portable Operating System Interface) 표준을 지켰기 때문에 로컬 파일 시스템처럼 분산 파일 시스템을 사용 가능
> 성능과 가용성을 위해 NAS를 사용, 용량을 증가시킬 때마다 높은 인프라 비용이 발생한다는 단점 (고가의 스토리지 시스템인 NAS를 사용)

##### NFS (Network File System)
*  NFS는 1984년에 Sun Microsystems에서 개발한 분산 파일 시스템
* 네트워크를 통하여 다른 호스트에 있는 파일을 공유
* *버전* NFSv2부터 사용되기 시작했고 현재 주류를 이루는 것은 NFSv3
* NFSv4 : 성능과 보안을 개선한 (2003년)
* NFSv4.1 : 클러스터 기반으로 확장 (2010년)
* NFS는 오래되었지만 지금도 지속적으로 발전하고 있는 분산 파일 시스템

##### CIFS (Common Internet File System)
* SMB(Server Message Block)를 바탕으로 보안 등의 기능을 개선해 Microsoft가 Windows에 적용한 분산 파일 시스템

*정리*
로컬 파일 시스템과 동일한 기능 제공
NAS를 사용하는 경우가 많기 때문에 NAS에 대한 높은 구매 비용 필요
NAS는 OwFS와 HDFS에 비하여 확장성이 크게 떨어짐

### OwFS(Owner-based File System)
> NHN이 자체적으로 개발한 파일 시스템

---
# Web Architecture
#naver_intern
## 확장성 있는 웹 아키텍처와 분산 시스템
1. 가용성 (Availability)
	*  몇 분간 서비스가 제대로 동작하지 않으면 회사는 큰 손실을 입음
	* 따라서 시스템은 항상 가용적이고 장애에 유연한 아키텍처를 가지는 것은 가장 기본적인 비즈니스 요구사항 
	* 분산 시스템에서 높은 가용성을 얻기 위해, 중요한 컴포넌트의 *이중화*와 실패가 발생했을 경우에 대한 *빠른 복구* 방법, 문제가 발생할 때 *일부만으로 동작*할 수 있게 해 전면 *장애가 발생하지 않게 하는 구성*(graceful degradation)이 필요
2. 성능 (Performance)
	* 웹 사이트의 속도는 사용성, 만족도 뿐 아니라 검색 엔진의 랭킹에도 중요한 영향
	* *빠른 응답 시간*과 *낮은 latency*를 위한 최적화된 시스템이 중요
3. 신뢰성 (Reliability)
	* 항상 똑같은 요청에는 똑같은 결과를 제공하는 것(시스템이 항상 정상 동작)
	* 데이터가 변하거나 업데이트되고 나면 업데이트된 새로운 데이터를 반환
4. 확장성 (Scalability)
	*  대규모의 분산 시스템에서라면 규모 자체는 확장성에서 고려해야 할 하나의 측면에 불과하다. 중요한 것은 더 많은 부하를 처리할 수 있도록 처리량을 증가시키기 위해 필요한 노력이다. 시스템의 확장성이란 시스템의 여러 특징이나 기능/비기능 한계 상황으로 설명될 수 있다. 예를 들어 얼마나 많은 추가적인 트래픽을 처리할 수 있는지, 저장 공간을 추가하기가 얼마나 쉬운지, 얼마나 더 많은 트랜잭션을 처리할 있는지와 같은 것들 말이다.
5. 관리성 (Manageability)
	* 쉽게 운용할 수 있는 시스템을 설계하는 것
	* 시스템의 관리성이란 운용(유지와 업데이트)의 확장성과 같은 말
	* 관리성이 좋아지려면 문제 발생 시 분석이 용이해야 하며 문제를 이해하기 쉬워야 함
	* 업데이트와 수정, 시스템 운용 자체가 쉬어야 함(주기적으로 하는 일을 실패나 예외 없이 수행 할 수 있게 하는것)
6. 비용 (Cost)
	* 비용은 물론 하드웨어와 소프트웨어 비용뿐만 아니라 시스템을 배포하고 관리하는 비용까지 포함
	* 비용에는 시스템이 빌드하는 데 걸리는 시간, 시스템을 실행시키는 데 드는 운용 노력의 양, 모든 고려해야 할 사항에 대해서 필요한 교육 비용까지 포함됨
	* 즉 비용은 시스템 소유에 필요한 모든 비용

### 읽기 관련 기술들
1. cache
2. 프록시
	* Collapsed Forwarding : 같거나 비슷한 요청을 하나의 요청으로 만들어 내는 것
	* 캐시와 비슷하지만 데이터나 문서를 저장하는 것이 아니라 요청을 최적화 하는 것
	* Squid, Varnish (오픈소스)
3. 인덱스
	* 많은 물리적 장치에 나눠져 있는 데이터를 찾을때 어디에 있는지 알 수 있는 방법
	* 데이터 양이 증가할 때 write 속도가 느림
4. 로드 밸런서
	* 요청을 여러 노드로 분산하는 역할
	* 랜덤, 라운드 로빈, 특정 범주에 따라 노드를 선택방법(CPU사용량, 메모리등)… 
	*  HAProxy (오픈소스)
	* 세션관련 이슈

### 쓰기 관련 기술들
1. 큐

---
멘토님은 간단한 요구사항

원본 url

 main 요구사항

1. 서비스에 호출한 url을 받아서 결과를 저장(캐싱)
	* URL = ark.com/sericeA/call?taregtURL=http://aaa.net/
	* 주기적인  refresh
	* 장애발생시 fallback

	** 범용성이 필요 (GET, POST, 쿠키관리... 구체적인 설계가 필요)

2. 서버는 필수로 두대이상
	* 같은 기능을 하는 서버

시연은 한대에 설치해서  VM장비를 이용해서 서버를 여러개처럼

서킷브레이커

우리가 구현할 것인가

- 설치의 강점
- plum(?)

feature list

     참고사항을 보고 벤치마킹
    없다면 잘 생각해보고 정리하기

내일 할일

비슷한 기능 같은목적의 어플리케이션 사용프로그램 리뷰

스펙정리하기

금요일까지 스펙 구체화

다음주 환경만들고 개발시작

내부적으로 관리하는것

어떤기능이 좋을지 나열해보기	

조사해오기

 5시~7시 리뷰-회의

중요한것

- 리뷰내용이 중요
- 관련있는 기술과 비교나열
- 발표자료로 사용이 될 수 있으니까 정리 잘하기
- 발표자료 형식으로 만들기(?) 간단하게

내일 이야기를 해서 피쳐리스트를 뽑기 제대로 안나오면 금요일에 회의

이번주 내로 피쳐리스트 뽑기

다음주 조사 + 개발

특징을 잡아오기 이게 왜 좋은지 얼마나 좋은지 이걸 왜써야 하는지

파일 시스템과 비슷하게

저장관리(분산캐시, 로컬캐





# 주제 : ark서버
> 서비스 요청을 중간에 가로채어 캐싱된 데이터로 응답
> 따라서 요청에 따른 응답데이터를 캐싱
> 서비스 서버의 장애 진단

# 주요 요구사항

1. 서비스에 호출한 url을 받아서 결과를 저장(캐싱)
   - URL = ark.com/sericeA/call?taregtURL=http://aaa.net/p?aa=bb
     - url처리를 어떻게 할것인지?
     - 범용성이 필요 (GET, POST, 쿠키관리... 구체적인 설계가 필요)
       - 쿠키의 경우  jwt를 이용
         JWT
         - 회원인증, 정보 교류에 사용
         - 두 개체 사이에 안정성 있게 정보를 교환하기에 적합한 방식 암호화와 검증이 가능
         - aaaaa.bbbbbb.ccccc (해더.내용.사인)의 형태로 생김
           해더 : 토큰의 타입과 해싱알고리즘을 지정
           내용 : key-value형태로 이루어져 있다
           사인 : 해더의 인코딩값과, 정보의 인코딩값을 합친후 주어진 비밀키로 해쉬를 하여 생성
           문제 : 암호화이슈
           덜 민감한 정보
       - REST API를 지원 해줄 수 있는가(http 1.1이상)
   - 주기적인  refresh (expire) - 신뢰성
     - data마다 다른  expire
     - 언제 할것인지
       - 유효시간이 만료되었을때(expired time)
         - 갱신 - 유효시간 동안 지속적으로 요청이 있는경우
         - 삭제 - 유효시간 동안 요청 횟수가 적은경우
       - 일정 주기마다 ex) naverTV 주간 인기 채널, top 100(시간 별) 등
   - 캐싱을 어떻게 할 것인
     - 주요하게 쓰이는 요청에 대해서만 캐싱
       - 주요하다, 자주쓰인다의 기준
       - request의 종류마다 다른 알고리즘을 적용(주기적인 refresh와 비슷)
         - LRU(least recently used) : 가장 오래 있었던 데이터 교체 
           - expire외에도 언제 캐시된 데이터인지에 대한 정보 필요
         -  FIFO(first-in-first-out) : 가장 오래된 데이터를 교체
         - LFU(least frequently used) : 가장 적게 사용된 데이터(카운터값이 필요)
         - RANDOM : 임의로 선택된 데이터
   - 장애발생시 failback, failover - 가용성
2. 서버는 필수로 두대이상
   - 같은 기능을 하는 서버
     - 분산캐시 + 로컬캐시 정책
       - 같은 스토리지를 사용
         - 싱크를 어떻게 맞출 것인가 - 신뢰성
       - 내부적인 로컬 캐시가 필요한가?
     - 로드밸런싱(?)
   - 공통 스토리지(캐시)
3. 기술 + 제품
   - 서킷브레이커
     - netfilx의  Hystrix
   - 백프레셔
     - debounce
     - throttle

##### 간단한 기능  workflow
1. 요청에 대한 응답
   - 요청
   -  request line의  path를 추출 후 파싱
   - 파싱된 request들이 캐싱되었는지 확인
     - 되어있으면 response
     - 안되어 있으면 서비스 서버에  request후 결과를 저장 ->  response
2. 캐싱
   - 캐싱이 안되어 있는경우
   - 스케줄링(일정시간마다  expire)
	   - quartz
		- expire시 메소드 실행 

### 할 일
* 구체적이고 심플한 feature list작성
	* 기능, 이름, 설명,issue 포함
* 시스템 구상도




# feature list
> 주요 요구사항을 바탕으로 feature list 작성

### 요청처리

1. 받는 요청은 body에  jwt형태(여러 api호출도 한번의 호출로 통합)
2. jwt형태의  body를 다시  url 형태로 복구
3. 요청에 대한 알맞은 데이터를  response body에  jwt형태로 반환

   jwt예시
   ```json
   {"target" : " [
   	{"url" : "http://tv.naver.com/top100", "method" : "get"},	
   	{"url" : "http://tv.naver.com/video/3", "method" : "post", "body" : "bodyString"}
   ]"}
   // 2,3번 라인을 각각  jwt로 만든다.
   {"target" " [
   	{"jwt" : "aaaa.bbbb.cccc"},	
   	{"jwt" : "hhhhh.ppppppp.sssss"}
   ]"}
   ```

### 캐싱
> 캐싱 할 데이터
> * url, response data
> * meta deta(refresh time, created time, 데이터 사용률(요청률), 실패횟수(?))
> [브라우저 cache](https://tomayko.com/blog/2008/things-caches-do)
> [스쿼드-proxy관련 오픈소스](https://github.com/Yongdae-Kim/HowToUseSquid)

캐싱 방법
   local cache(memory)과 remote storage의 2 단계
   * local cache(memory) : key - value형태로  url - response를 저장(java의 hashMap 또는  redis를 이용)
     1. refresh에 대한 고려를 하지않는  LRU형식의 캐싱
     2. 일정 주기마다  remote storage에서 높은 요청률을 가진 데이터를 저장
     **issue** : 1, 2번을 고려하여 두 종류의 캐싱을 할지 memory size등을 고려하여 하나만을 선택할지
   - OwFS와 HDFS중에 한가지를 선택
     - OwFS를 쓸 수 없는 상황인것 같아  HDFS를 쓸 예정
     - 일정한 주기(refresh time)마다 데이터를 갱신(remote storage는 삭제에 대해서는 고려하지 않음)
1.  meta data관리
	*  **issue** : *어떻게 관리를....잘 모르겠습니다.*
	1. remote storage의 메모리에 hash나  tree형태로 가지고 있어서 refresh time마다 새로 갱신
	2. meta data만 관리하는 서버를 따로 두어 관리
2. url이  memory와 remote storage에 있는지 탐색
	* memory에서  miss가 발생하면  remote storage를 탐색
3. 캐싱되어 있지 않은 요청은  service server에 요청(cache miss)
4. refresh시간이 되었을 때 service server 요청하여 데이터 갱신

### 서킷브레이커

1. service 서버로의 요청이 실패했을 경우 해당 url 실패횟수를 증가
   * 성공시 실패횟수 초기화
   * **issue** : semaphore를 사용?
2. serice 서버로의 요청-응답 대기 시간이 일정 시간보다 길어지면 이상 감지
3. 일정 실패 횟수를 넘어가면 장애로 판단
   * 더 이상  service 서버로 요청 X
   * remote storage에 있는 데이터로 응답
   * 장애 알림