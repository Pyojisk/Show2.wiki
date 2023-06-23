### 환경
```
ADS(Azure Data Studio SQL Server)
-- Windows 10
Version: 1.44.1 (system setup)
Commit: 8f53a316fa00a98264f1ab119641cd540b5af25c
Date: 2023-06-01T02:12:48.765Z
VS Code: 1.70.0
Electron: 19.1.8
Chromium: 102.0.5005.167
Node.js: 16.14.2
V8: 10.2.154.15-electron.0
OS: Windows_NT x64 10.0.19045 (windows 10 Enterprise)

ADS(Azure Data Studio SQL Server Profiler Extension)
Version: v0.12.2

-- MacOS
Version: 1.43.0
Commit: b790d700898b1095d83e62f0de14678a58222520
Date: 2023-04-10T23:12:47.777Z
VS Code: 1.67.0
Electron: 19.1.8
Chromium: 102.0.5005.167
Node.js: 16.14.2
V8: 10.2.154.15-electron.0
OS: Darwin x64 22.3.0

ADS(Azure Data Studio SQL Server Profiler Extension)
Version: v0.12.2
```

### 오류 내용
```
1. 재연(Steps to Reproduce)
 1.1 로그인접속(dbo, owner 권한 계정)
 1.2 ALT + P 프로파일러 실행 
 1.3 Enter a session name : ADS_Standard_OnPrem(기본값) click Start
2.오류결과 
 2.1. An Exception Occurred While Executing a Transact-SQL Statement or Batch
 2.2. The specified buffer size is less than the minimum size.
```
Azure Data Studio 오류
 ![Profiler1](https://github.com/Pyojisk/Show2/assets/118336684/95374933-45d0-4cde-9f46-4deb45d22aa2)
SSMS 정상
![Profiler2](https://github.com/Pyojisk/Show2/assets/118336684/1da6e542-539e-4d39-9e77-a427cdcc0a3e)
```
3.원인
 3.1. XE Profiler는 SSMS와 Azure Data Studio SQL Server Profiler Extension에서 모두 사용 가능합니다.
 SSMS의 경우는 로그인 상태에서 바로 실행이 됩니다.
 3.2. Azure Data Studio SQL Server Profiler Extension에서 XE Event가 동작 되려면 이벤트를 등록 및 최소한의 메모리를 등록해야 사용이 가능합니다.
```
![Profiler3](https://github.com/Pyojisk/Show2/assets/118336684/72a54370-8c6c-4f0d-b602-5f2e5a2fe0ae)
```
4.해결방법
 4.1 이벤트 활성화(dbo, owner 권한으로 실행해야함)
 4.2 이벤트 이름은 
  1.3의 "Enter a session name"과 동일해야 합니다. (Default : ADS_Standard_OnPrem)
 4.3 이벤트 등록 아래 쿼리 실행
5.검색어 및 참조
 5.1 검색어 : "The specified buffer size is less than the minimum size"
 5.2 참조 문헌
  https://techcommunity.microsoft.com/t5/azure-database-support-blog/lesson-learned-295-the-specified-buffer-size-is-less-than-the/ba-p/3721340
  https://learn.microsoft.com/ko-kr/sql/t-sql/statements/create-event-session-transact-sql?view=sql-server-ver16
```

![Profiler4](https://github.com/Pyojisk/Show2/assets/118336684/407e024c-e8a8-40c1-b854-ed91414e7412)
### 이벤트 등록 쿼리
```sql
use [master]
GO
CREATE EVENT SESSION [ADS_Standard_OnPrem] ON SERVER -- SSMS → SERVER, Azure Data Space Cloud → DATABASE
					ADD EVENT sqlserver.attention(
						ACTION(package0.event_sequence,sqlserver.client_app_name,sqlserver.client_pid,sqlserver.database_id,sqlserver.username,sqlserver.query_hash,sqlserver.session_id,sqlserver.client_hostname)
						WHERE ([package0].[equal_boolean]([sqlserver].[is_system],(0)))),
					ADD EVENT sqlserver.existing_connection(SET collect_options_text=(1)
						ACTION(package0.event_sequence,sqlserver.client_app_name,sqlserver.client_pid,sqlserver.username,sqlserver.session_id,sqlserver.client_hostname)),
					ADD EVENT sqlserver.login(SET collect_options_text=(1)
						ACTION(package0.event_sequence,sqlserver.client_app_name,sqlserver.client_pid,sqlserver.username,sqlserver.session_id,sqlserver.client_hostname)),
					ADD EVENT sqlserver.logout(
						ACTION(package0.event_sequence,sqlserver.client_app_name,sqlserver.client_pid,sqlserver.username,sqlserver.session_id,sqlserver.client_hostname)),
					ADD EVENT sqlserver.rpc_completed(
						ACTION(package0.event_sequence,sqlserver.client_app_name,sqlserver.client_pid,sqlserver.database_id,sqlserver.username,sqlserver.query_hash,sqlserver.session_id,sqlserver.client_hostname)
						WHERE ([package0].[equal_boolean]([sqlserver].[is_system],(0)))),
					ADD EVENT sqlserver.sql_batch_completed(
						ACTION(package0.event_sequence,sqlserver.client_app_name,sqlserver.client_pid,sqlserver.database_id,sqlserver.username,sqlserver.query_hash,sqlserver.session_id,sqlserver.client_hostname)
						WHERE ([package0].[equal_boolean]([sqlserver].[is_system],(0)))),
					ADD EVENT sqlserver.sql_batch_starting(
						ACTION(package0.event_sequence,sqlserver.client_app_name,sqlserver.client_pid,sqlserver.database_id,sqlserver.username,sqlserver.query_hash,sqlserver.session_id,sqlserver.client_hostname)
						WHERE ([package0].[equal_boolean]([sqlserver].[is_system],(0))))
					ADD TARGET package0.ring_buffer(SET max_events_limit=(1000))
					WITH (EVENT_RETENTION_MODE=ALLOW_SINGLE_EVENT_LOSS,MAX_DISPATCH_LATENCY=5 SECONDS,MAX_EVENT_SIZE=0 KB,MEMORY_PARTITION_MODE=PER_CPU,TRACK_CAUSALITY=ON
					,STARTUP_STATE=OFF,MAX_MEMORY=256 MB ---- 최소값은 256 MB
					)

 * ON SERVER -- SSMS → SERVER, Azure Data Space Cloud → DATABASE
 * MAX_MEMORY=256 MB (최소값은 256 MB)

/* 세션 삭제
DROP EVENT SESSION [ADS_Standard_OnPrem]  ON SERVER  
*/
```