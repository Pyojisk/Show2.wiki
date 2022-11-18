### 로그인 계정 생성
```sql
CREATE LOGIN MyNewAdminUser  
	WITH PASSWORD = N'password1!' MUST_CHANGE,  
	CHECK_POLICY = ON,  
	DEFAULT_DATaBASE = Ticket2000,  
	CHECK_EXPIRATION = ON;  
Go

 * MUST_CHANGE 로그인 비밀번호 강제 변경 알람.
   sqlcmd error 메세지 - 원인 : 계정의 암호를 변경해야 합니다.
```
### 로그인 계정 조회
```sql
 select * from sys.server_principals where name like 'MyNew%' order by modify_date desc
```
### 사용자 계정 생성
```sql
CREATE USER [MyNewAdminUser] FOR LOGIN [MyNewAdminUser]
 * 로그인 계정이 먼저 존재(만들어진후)한 다음 생성함.
```
### 사용자 계정 조회
```sql
 select * from sys.database_principals where name like 'MyNew%'
```
### Clinet Command Tool(windows환경)
```
 확인프로그램명 : sqlcmd
 windows 경로 : C:\Program Files\Microsoft SQL Server\110\Tools\Binn
 로그인 확인 명령어 :  sqlcmd -S 172.25.5.211 -U MyNewAdminUser -P abcd
```
### Clinet Command Tool 비밀번호 변경(windows환경)
```
 비밀번호 변경 명령어 :  sqlcmd -S 172.25.5.211 -U MyNewAdminUser -P password1! -Z password1!_Change
 --cmd.exe
 C:\Program Files\Microsoft SQL Server\110\Tools\Binn>sqlcmd -S 172.25.5.211 -U MyNewAdminUser -P password1! -Z password1!_Change
 1>_
```
### Clinet Command Tool(MacOS환경)
```
 확인프로그램명 : sqlcmd
 경로 : /opt/homebrew/Cellar/mssql-tools/17.10.1.1/bin
 Repository :  brew tap microsoft/mssql-release 
  * 다른 tap(Repository) 등록시 install 실행하면 오류 발생할 수 있음.(2022/11/18 기준)
 1. ~/ brew tap microsoft/mssql-release
 2. ~/ brew update
 3. ~/ brew install microsoft/mssql-release/mssql-tools
```
### Clinet Command Tool 비밀번호 변경(MacOS환경)
```
 비밀번호 변경 명령어 :  sqlcmd -S 172.25.5.211 -U MyNewAdminUser -P password1! -Z password1!_Change
 --bash
 /opt/homebrew/Cellar/mssql-tools/17.10.1.1/bin sqlcmd -S 172.25.5.211 -U MyNewAdminUser -P password1! -Z password1!_Change
 1>_
```

