### 로그인 계정 생성
```sql
CREATE LOGIN MyNewAdminUser  
	WITH PASSWORD = N'abcd',  
	CHECK_POLICY = OFF,  
	DEFAULT_DATaBASE = Ticket2000,  
	CHECK_EXPIRATION = OFF;  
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
### Clinet Command Tool
```
 확인프로그램명 : sqlcmd
 windows 경로 : C:\Program Files\Microsoft SQL Server\110\Tools\Binn
 로그인 확인 명령어 :  sqlcmd -S 172.25.5.211 -U MyNewAdminUser -P abcd
```
### Clinet Command Tool 비밀번호 변경(windows환경)
```
 비밀번호 변경 명령어 :  sqlcmd -S 172.25.5.211 -U MyNewAdminUser -P abcd -Z abcd_Change
 --cmd.exe
 C:\Program Files\Microsoft SQL Server\110\Tools\Binn>sqlcmd -S 172.25.5.211 -U MyNewAdminUser -P abcd -Z abcd_Change
 1>_
```


