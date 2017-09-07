# Maven
> 빌드 툴, 프로젝트 관리 툴
> Ant보다 자유도는 낮지만 라이브러리 관리기능이 추가 됨
> 요즘은 gradle이 대세
***

## Maven
  * 빌드 : 소스코드와 테스트 코드를 컴파일 한다. 
  * 패키지 & 배포 : jar, war, exe등의 배포가능한 파일을 만들어 낸고 로컬 또는 원격 저장소에 배포 할 수 있다.
  * 라이브러리 관리 : pom.xml에 의존성을 통해 외부 라이브러리를 사용한다.

#### 명령어 순서
mvn compile -> mvn test complie -> mvn test -> mvn package -> mvn install -> mvn deploy