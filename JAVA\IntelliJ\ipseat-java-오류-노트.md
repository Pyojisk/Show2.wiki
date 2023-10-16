### ipseat java 오류 노트
```
 	   1.1 오류내용 : LoggerFactory.getLogger(SeatController.class) Run with --stacktrace option...
 	   → private static System LoggerFactory; 주석으로
 	   LoggerFactory.getLogger(SeatController.class incompilation 오류가 발생이 해제됨.
 	   import org.slf4j.LoggerFactory; 로 만으로도 함수가 동작하는 것으로 예상됨.
 	   1.2 오류내용 : Could not resolve placeholder ...
 	   →

 	   1.3 DB 연결 및 config 사용법
 	   → https://blog.jiniworld.me/69
 		jdbc-url: jdbc:sqlserver://103.129.187.39:11433;databaseName=ipseat (원본)
 		username: ipseat
 		password: ENC(oRpyfbtzv4sTWVJQBCg7doVRpauULK7I)

 		1.3.1 Controller -> Service -> DAO -> *Mapper.xml // DB vs Service(DAO) vs myBatis(XML) 개념
 		  https://onlyformylittlefox.tistory.com/14

 	   --tests * --stacktrace
 	   1.4 프로파일
 	   VM : -Dspring.profiles.active=dev
 	   agrument : -Pprofile=dev
 	   1.5 annotation debuggin
 	   https://stackoverflow.com/questions/8587096/how-do-you-debug-java-annotation-processors-using-intellij
 	   https://oingdaddy.tistory.com/393

 	   1.5 로그한글깨짐
 		Run/Debug Configurations (Edit Configuration) > Tomcat Server > [해당서버] 의
 		VM options에 -Dfile.encoding=UTF-8 을 추가해 주어 해결하였다.
 	   →	https://lifere.tistory.com/291 (해결)

 	   1.5 디버그
 		조건 : beanName = "databaseConfig"

 	   1.6 어노테이션 철학
 		https://steady-coding.tistory.com/460

 	   1.7 스프링부트 실행순서
 		https://velog.io/@kyle/Spring-boot-%EC%A0%95%EB%A6%AC

 	2. spec
 		1. 개발 스펙
 		1) Client 좌석도 기능
 			1) React 16.13.1
 			2) D3 v5
 			3) ES8 (compile result : ES5)

 		2) Admin 기능(admin for interpark)
 			1) Spring boot 2.3.2
 			2) Open Jdk 11.0.7
 			3) ES5
 			4) undertow 2.1.3.final(Spring boot internal WAS)
 			5) nginx 1.18.0
 		※ 2020-08-14 (금) 오후 3:32
 		※ http://wiki.interpark.com/pages/viewpage.action?pageId=56080337
 	3. Q&A
 		3.1 STG DB 주소는?
 		3.2 인터파크에서 운영하는 domain 및 nGinX route 설정 확인 방법
 		3.3 profile dev 또는 local 어는것을 사용하는가?

 		3.4 DB 연결없이 프로젝트구성 방법
 		   3.4.1 dependencies Spring-Data-JPA 추가 됨.
 		   오류 유형 : Failed to configure a Datasource : 'ur' attribute is not specified and no embedded datasource could be configured.
 		   참조 : https://velog.io/@u-nij/Spring-Boot-React.js-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EC%84%B8%ED%8C%85

 		3.5 spring boot 와 react App을 함께 실행 및 패키징하는 방법
 		   3.5.1 주체는 컴파일 도구입니다.
 		     진행 순서 : react를 빌드(webpack:build폴더)→ java로 copy → jar 패키지 구성
 		     참조 : https://sundries-in-myidea.tistory.com/71 (Maven 버전)
 		             https://lemontia.tistory.com/912 (Gradle 버전)
 		   3.5.2 build.gradle 작업내용
 		     plugins 추가 해야지만 npm 명령어를 사용할 수 있다
 			plugins {
 			    id 'org.springframework.boot' version '2.5.3'
 			    id 'io.spring.dependency-management' version '1.0.11.RELEASE'
 			    id 'java'
 			    id "com.moowork.node" version "${mooworkNodeVersion}" // node명령을 사용할 수 있도록 해주는 plugin 선택사항
 			}
 		     참조 : https://compogetters.tistory.com/110 (Gradle 버전)
 		3.6 React와 springboot간 CORS 해결 방법
 		   3.6.2 기본port - React :3000, sprintboot : 8080 상호간 port 차단은 없으며 각각 서비스를 구동해야한다. 자동화하려면 build.gradle를 이용할 것.
 		   3.6.3 WebMvcConfigurer 를 상속받은 config를 구성 WebConfig.java
 		   샘플)
 			@Configuration
 			public class WebConfig implements WebMvcConfigurer {
 			    @Override
 			    public void addCorsMappings(CorsRegistry registry) {
 				registry
 					.addMapping("/api/**")
 					.allowedOrigins("http://localhost:3000")
 				;
 			    }
 			}
 		   참조 : https://lemontia.tistory.com/912
 		   3.6.4 리액트의 철학
 		   참조 : https://www.rinae.dev/posts/a-complete-guide-to-useeffect-ko
 		   3.6.5 리덕스
 		   참조 : https://kyounghwan01.github.io/blog/React/redux/redux-basic/#%E1%84%8F%E1%85%A5%E1%86%B7%E1%84%91%E1%85%A9%E1%84%82%E1%85%A5%E1%86%AB%E1%84%90%E1%85%B3%E1%84%8B%E1%85%A6%E1%84%89%E1%85%A5-redux-%E1%84%89%E1%85%A1%E1%84%8B%E1%85%AD%E1%86%BC%E1%84%92%E1%85%A1%E1%84%80%E1%85%B5
 		   3.6.5 리덕스 computed property 원리 샘플(원리는 없음)
 		   참조 : https://velog.io/@velopert/Redux-3-%EB%A6%AC%EB%8D%95%EC%8A%A4%EB%A5%BC-%EB%A6%AC%EC%95%A1%ED%8A%B8%EC%99%80-%ED%95%A8%EA%BB%98-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0-nvjltahf5e
 				예제) https://codesandbox.io/s/o9q7mj6o9y?file=/src/store/modules/waiting.js
 				const INCREASE = "seatCanvas/INCREASE";
 				const SeatCanvasReducer =
 				    {
 					[INCREASE]: (state, action) => ({
 					    ...state,
 					    number: state.number + 1
 					}),
 					DEL : () => 'GG1'
 				}
 				SeatCanvasReducer[INCREASE]('A','B')
 				SeatCanvasReducer['seatCanvas/INCREASE']('A','B')

 		3.7 java 인터페이스 구현(implemets)하지 않고 사용을 할 수 있는것인가?
 		   3.7.1 @MapperScan 후 Interface를 선언 후 바로 함수를 호출한다.
 		   3.7.2 다른 @Override한 메소드에서 interface의 함수를 호출한다.
 		     답변) @Autowired가 필드로 주입될때 생성잘를 만든이후기 때문에 Instance가 존재하므로 호출할 수가 있다.
 		         주) @Autowired Descrition 발췌
 		   참조 : https://twofootdog.github.io/Spring-DAO%EC%99%80-Mapper%EC%9D%98-%EC%B0%A8%EC%9D%B4%EC%A0%90/
 		3.8 읽어봐야할 것
 		   3.8.1 ClassLoader
 		3.9 myBatis 와 dataSource 관계
 		   3.9.1 상호관계에 대하여 Bean, 설정파일, 매핑, 경로리소스 호출 및 다이어그램 그림을 그려보자
 		   참조 : https://velog.io/@mumuni/MyBatis%EB%A5%BC-Springboot%EC%97%90%EC%84%9C-%EC%82%AC%EC%9A%A9%ED%95%B4%EB%B3%B4%EC%9E%90
 		   3.9.2 질문
 		      3.9.2.1 @Config로 구성된 java코드(class)는 누가 호출을 하는가?
 		      → gradle : Mybatis는 환경구성(sigletone)으로 설정되고 Datasource의 Interface를 찾아 사용한다.
 		      3.9.2.2 Mabatis와 HikariCP는 어떻게 연결이 될수가 있는것일까?
 		      → mybatis-spring-boot-starter(gradle 또는 POM.xml) 의존성을 추가, 또한 자동설정까지 포함된다
 		      자동설정 : MybatisProperties class가 yml의 mapper-locations와 연결된다
 		      3.9.2.3 설정방법
 		      → 3가지 방법
 		      1) mapper xml + DAO pattern
 		      2) mapper xml + Mapper interface
 		      3) annotation + Mapper interface(ezSeat 프로젝트이 선택한 방법)
 		      원리 : interface는 하위 class를 만들어 구현(impl @override)해야한다.
 		      3)번 방식은 직접 구현하지 않고 @mapperscan을 사용하여 bean으로 등록 후 field 참조로 인스턴스를 호출한다.
 		      일반적인 사용자 로직 순서 : controller → serviec → DAO → mapper.xml
 		      3)번 로직순서 controller → serviec → bean(config) → mapper.xml
 		3.10 @Controller의 자유도
 		   3.10.1 파라미터 개수와 타입, 리턴타입을 자유롭게 결정 할 수 있다.
 		   참조 : https://springsource.tistory.com/12?category=465780
 				https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=priince&logNo=221441811771
 				https://www.egovframe.go.kr/wiki/doku.php?id=egovframework:rte2:ptl:annotation-based_controller
 		   3.10.2 handler method 구현 원리(순서에 자유로운 파라미터, 리턴타입)
 		      → 파라미터 : LinkList 사용. getDefaultArgumentResolvers 메소드 자동등록
 		          리턴타입 : ArrayList 사용. getDefaultReturnValueHandlers 메소드
 			  구현방법 : 위의 자료구조와 Controller의 실행 메소드의 Reflection 또는 Local 변수와 관련된 Table 정보를 참고하여
 			   메소드의 정의된 파라미터에 맞추어 Obj에 담아서 호출하는것으로 추정됨.
 		   참조 : https://xxxelppa.tistory.com/333





 		      https://e2e2e2.tistory.com/12

 		3.80 작업환경
 			jdbc-url: jdbc:sqlserver://103.129.187.39:11433;databaseName=ipseat
 			username: ipseat
 			password: ENC(oRpyfbtzv4sTWVJQBCg7doVRpauULK7I)

 		   요청 URL: http://ticketseat.interpark.com/assets/js/jquery/jquery.min.map
 		3.81 스터디를 위한 오늘의 검색어
 		   3.81.1 java 웹컨테이너 스프링컨테이너 분리
 		   3.81.2 네트워크프로그래밍
 			https://velog.io/@emplam27/CS-%EA%B7%B8%EB%A6%BC%EC%9C%BC%EB%A1%9C-%EC%95%8C%EC%95%84%EB%B3%B4%EB%8A%94-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%EC%86%8C%EC%BC%93-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D%EA%B3%BC-Handshaking
 		   3.81.3 동시접속 10만
 			https://shdkej.com/100k_concurrent_server/
 		   3.81.4 인터페이스를 구현시 implements MultipartResolver overraid를 하지 않아도 되는것인가?
 			예) CommonsMultipartResolver
 			→ CommonsMultipartFile, StandardMultipartFile 클래스에서 구현되어 있음.

 		3.82 콘트롤러 호출 샘플
 			http://127.0.0.1:12000/admin/seat/BgFileUpload?planTypeCd=400
 			http://127.0.0.1:12000/admin/seat/BgFileDownload?fn=img_1658109741754
 			http://127.0.0.1:12000/admin/seat/ExcelFileUpload?planTypeCd=400
 		   3.81.4 Map(base → rect,circle,poly,layer,line → seat) Hierarchy 구조 호출
 			http://127.0.0.1:12000/admin/seat/mngSeatSavePhySeatMap?PhySeatMap=400
 			planType=ZONE
 			bi=
 			bf=
 			&width=100&height=200&zone_id=Z0000000001&zi=Z3

 			s=
 			 {"userSeq":500,"s":[{"seat_id":"id01","block_id":"bk_02","use_yn":"Y"}]}
 			zi =
 			 {}
 			blockarea_txt =
 			 {"seatBlockAreaTxt":[{"block_id":"bk_02","block_nm":"b_nm"}]}
 			mapbase =
 			 {"plan_seq":"001","plan_type":"ZONE","zd":[{ "첫번째" : 1,"gtype":"ZONE_RECT","zsize":"10,20","zid":"RGN001","zone_bgimg":"zone_bgimg01","id":"RGN001","gtype":"RECT","lc":"rgb(0, 0, 0)","ls":"1","crd":{"x":10,"y":11},"size":{"w":20,"h":21},"fc":"rgb(0, 0, 0)"}, { "두번째" : 2,"gtype":"ZONE_RECT","zsize":"11,22","zid":"RGN001","zone_bgimg":"zone_bgimg11","id":"RGN001","gtype":"RECT","lc":"rgb(0, 0, 0)","ls":"1","crd":{"x":20,"y":21},"size":{"w":20,"h":21},"fc":"rgb(0, 0, 0)"}]}
 		   3.81.5 로컬공연장DB 호출
 			http://127.0.0.1:12000/admin/interpark/getOpenInterlockPlacePopup?vPlaceCode=14000288&vGoodsCode=17005385&vPlaySeq=001&vFlag=S

 	https://code-masterjung.tistory.com/123
 	https://simsimjae.tistory.com/463
 	https://driip.me/b812974b-3974-46e3-829e-1476b9b30c94

 	typescript
 	https://joshua1988.github.io/ts/usage/mapped-type.html#%EB%A7%B5%EB%93%9C-%ED%83%80%EC%9E%85-%EC%8B%A4%EC%9A%A9-%EC%98%88%EC%A0%9C-2
 	https://joshua1988.github.io/ts/intro.html
 	https://engineering.tableau.com/really-advanced-typescript-types-c590eee59a12
 	https://typescript-kr.github.io/pages/utility-types.html
```