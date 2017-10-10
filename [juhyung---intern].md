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
