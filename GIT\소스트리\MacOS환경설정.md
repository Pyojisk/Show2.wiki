### 알림
```
* 2021-03-01 이후로 자격증명 서비스 중지됨
   https로 접근시 Token을 사용한 방법으로 설명되었음.
```

### 인증설정
```
인증계정 : jspyo02xx@gmail.com
사용자아이디 : ticketEnt
호스트 : bitbucket.org
인증 : OAuth
프로토콜 : https

일반(정보)
이름 : nadia1xxxg
이메일 : nadia1xxxg@interpark.com
```

### 클론시 계정설정
```
서비스경로 : http://gitlab.interpark.com/
사용자아이디 : N0370x
비밀번호 : axxxxxxxx!
```

### 오류
```
문제 : "http basic: access denied"
해결방법
 1. 인증계정 설정파일 삭제
    1.1 경로 : ~/Library/Application Support/SourceTree
       공백을 포함한 경로일경우는 "\" 추가후 변경한다 
       예) cd Application Support (X)
         → cd Application\ Support(O)
    1.2  폴더 내 hostusernamemap파일에는 각 호스트별로 저장된 계정정보가 저장되어 있고 
        {계정}@STAuth-gitlab.xxx.com 또는 {계정}@STAuth-bitbucket.org파일은 
        해당 원격 저장소 계정에 대한 패스워드 정보가 들어있습니다. 
	접속정보를 갱신하기 위해  위 두 파일을 삭제해 주세요
    1.3  1.2 이후 소스트리를 실행한 뒤 원격 저장소에 접근해 보면 Authentication Required 팝업창이 뜨고, 
        이때 다시 계정정보(클론시 계정설정)를 입력해 주면 원격저장소에 권한 오류없이 접근 할 수 있습니다.
* 참조 : https://ifuwanna.tistory.com/258
```
