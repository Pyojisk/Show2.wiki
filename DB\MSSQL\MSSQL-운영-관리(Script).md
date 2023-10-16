### 현재 프로세스 확인
```sql
use [master]
go
CREATE PROCEDURE [dbo].[sp_Now]
	@nSecond		INT		= 0
AS 

--Select  A.Session_id,login_name,Host_Name,client_net_address, object_name(sql_text.objectid) ,Command,ProGram_Name,Login_Time--,Text
--From sys.dm_exec_requests  A 
--Inner Join sys.dm_exec_sessions B
--On A.session_id = B.session_id
--And B.status <>'sleeping'
--And A.Sql_Handle is not null
--Inner Join sys.dm_exec_connections C
--On A.session_id = C.session_id
--cross apply sys.dm_exec_sql_text(sql_handle) as sql_text 
--ORder by login_name


	Select dr.session_id,convert(varchar,dr.start_time,121) start_time , convert(varchar,datediff(ss,dr.start_time,getdate())) +' Sec' ExecuteTime ,dr.status,dr.command
		,DB_NAME(st.dbid) dbname		
		,ds.host_name
		,OBJECT_NAME(st.objectid,st.dbid) SQL
		,login_name  
		,st.dbid
		,st.objectid, ds.[program_name]
		,client_net_address
		,dr.blocking_session_id
	FROM  sys.dm_exec_requests AS dr
		CROSS APPLY  sys.dm_exec_sql_text(dr.sql_handle) AS st
		INNER JOIN sys.dm_exec_sessions AS ds
		ON (dr.session_id = ds.session_id)
		INNER JOIN sys.dm_exec_connections AS dc
		ON (dr.session_id = dc.session_id)
		CROSS APPLY sys.dm_exec_sql_text(dc.most_recent_sql_handle) AS stp
	WHERE  dr.session_id >= 51
		AND  dr.session_id <> @@SPID  -- remove itself.
		AND  ds.[program_name] NOT LIKE '%Profiler%'
		AND  ds.[program_name] NOT LIKE '%프로파일러%'
		AND  ds.[program_name] NOT LIKE '%DatabaseMail%'
		AND	 convert(varchar,datediff(ss,dr.start_time,getdate())) >= @nSecond
		--AND  ds.login_name NOT IN ('TOURPARK\Administrator', 'TOURPARK\sqladmin', 'NT AUTHORITY\SYSTEM', 'TICKET2000\sqlsvc')
		--AND  ISNULL(OBJECT_NAME(st.objectid, st.dbid), '') NOT IN ('usp_DBProcessesMonitor'
		--                                                        , 'usp_LockQueryMonitor'
		--                                                        , 'usp_LongQueryMonitor'
		--                                                        , 'usp_HangServerMonitor'
		--                                                        )        
	Order by start_time   

```

### 현재 lock실행 프로세스 확인
```sql
use [master]
go

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
CREATE PROCEDURE [dbo].[SP_smLock]          
AS    
BEGIN     
	SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED        
	SET NOCOUNT ON        
  
	-- Lock Tree Info     
	DECLARE @Lock_Tree TABLE  
	( SEQ INT IDENTITY(1,1), Depth INT, Lock_Tree VARCHAR(MAX), Blocker INT, Waiter INT, SP VARCHAR(MAX))  
	-- SP Info  
	DECLARE @tempDBCC TABLE         
	( eventtype VARCHAR(255), parameters INT, eventinfo NTEXT )         
  
	-- Depth = 0   
	INSERT INTO @Lock_Tree (Depth, Lock_Tree, Blocker, Waiter)   
	 SELECT 0, CAST(spid AS VARCHAR(100)) spid , spid, blocked  
	 FROM master.dbo.sysprocesses   
	  WHERE blocked = 0   
		AND spid IN (SELECT blocked FROM master.dbo.sysprocesses WHERE blocked <> 0)  
	 GROUP BY spid, blocked
  
	-- Depth >= 1   
	DECLARE @Max_depth INT  
	SET @Max_depth = 30 -- 적절히 변경  
  
	WHILE (1=1)  
	BEGIN   
	 INSERT INTO @Lock_Tree (Depth, Lock_Tree, Blocker, Waiter)   
	 SELECT LT.DEPTH + 1 AS Depth , LT.Lock_Tree + ' > ' + CONVERT(VARCHAR(MAX), PC.spid) AS Lock_Tree ,   
	   PC.spid AS Blocker, PC.blocked AS Waiter  
	 FROM @Lock_Tree LT  
	 LEFT JOIN master.dbo.sysprocesses PC  
	 ON LT.Blocker = PC.blocked  
	  WHERE DEPTH IN (SELECT MAX(DEPTH) FROM @Lock_Tree)  
		AND PC.spid <> PC.blocked  
  
	-- Max Depth <= 30   
	 IF @@ROWCOUNT = 0 OR @Max_depth <= 1   
	  BREAK   
	 SET @Max_depth = @Max_depth - 1  
	END   
  
	-- SP Info Update    
	DECLARE @session_id INT    
	DECLARE @MaxCnt INT  
	DECLARE @Cnt INT    
	SET @Cnt = 1  
	SELECT @MaxCnt = MAX(SEQ) FROM @Lock_Tree  
  
	WHILE @Cnt <= @MaxCnt  
	 BEGIN         
	  SELECT @session_id = Blocker FROM @Lock_Tree WHERE SEQ =  @Cnt  
	  DELETE @tempDBCC     
	  INSERT @tempDBCC (eventtype, parameters, eventinfo)         
	   EXEC ('dbcc inputbuffer(' + @session_id  + ') WITH NO_INFOMSGS')         
	  UPDATE @Lock_Tree       
	  SET  SP = (select top 1 eventinfo from @tempDBCC )    
	   WHERE  Blocker = @session_id        
	  SET @cnt = @cnt + 1      
	 END         

	SELECT * FROM @LOCK_TREE

	-- Lock Info  
	SELECT LT.Depth, REPLICATE('     ', LT.Depth)+ CONVERT(NVARCHAR(20), LT.Blocker) AS LockTree,  
	  CONVERT(CHAR(10), CAST((PC.waittime / 1000) * 1.1574074074074073E-5 AS datetime) , 108) AS [Wait_Time],  
	  RQ.Command, LT.SP,   
	  SUBSTRING(SH.text, (RQ.statement_start_offset /2 )+1,    
	  ((CASE RQ.statement_end_offset WHEN -1 THEN datalength(SH.text)     
	   ELSE RQ.statement_end_offset END - RQ.statement_start_offset)/2)+1) AS Executing_Stmt,  
	  PC.HostName, PC.Program_Name, CN.client_net_address AS IP, PC.nt_username AS NT_user_name, PC.Loginame,  
	  PC.CPU, PC.Physical_IO  
	FROM @Lock_Tree LT  
	 LEFT JOIN master.sys.sysprocesses PC  
	 ON LT.Blocker = PC.spid   
	 LEFT JOIN sys.dm_exec_requests RQ   
	 ON LT.Blocker = RQ.session_id   
	 CROSS APPLY sys.dm_exec_sql_text (RQ.sql_handle) SH    
	 LEFT JOIN sys.dm_exec_connections CN  
	 ON LT.Blocker = CN.session_id  
	ORDER BY LT.Lock_Tree  
  
END  

```

### 객체 및 문자열 조회
```sql
use [ticket2000]
go

/*
	@iFind : 검색 데이터
	@iFlag : PC:검색테이블이 있는 프로시져검색/ TN:테이블명 / PN:프로시져명
*/
CREATE Proc Proc_Find
		@iFind		varchar(100)
	,	@iFlag		varchar(2)	= 'PC'
as

	IF 'PC' = @iFlag 
	Begin
		SELECT top 1000 sp.type AS [TYPE],name, ISNULL(smsp.definition, ssmsp.definition) AS [Definition],* 
		FROM sys.all_objects AS sp 
		LEFT OUTER JOIN sys.sql_modules AS smsp 
		ON smsp.object_id = sp.object_id 
		LEFT OUTER JOIN sys.system_sql_modules AS ssmsp 
		ON ssmsp.object_id = sp.object_id
		WHERE (sp.type = N'P' OR sp.type = N'RF' OR sp.type='PC' OR sp.type='FN')
		and( SCHEMA_NAME(sp.schema_id)=N'dbo') 
		and ( smsp.definition like '%' +@iFind+ '%')
		Order by SP.name, Create_date desc
	End
	Else If 'U' = @iFlag 
	Begin
		Select * From Sysobjects
		where	Type = 'U'
		And		Name Like '%' +@iFind+ '%'
		order by name, crdate desc
	End
	Else If 'P' = @iFlag 
	Begin
		Select * From Sysobjects
		where	Type = 'P'
		And		Name Like '%' +@iFind+ '%'	
		order by name, crdate desc
	End
	Else If 'F' = @iFlag 
	Begin
		Select * From Sysobjects
		where	Type in('FN', 'TF')
		And		Name Like '%' +@iFind+ '%'	
		order by name, crdate desc
	End
	Else If 'S' = @iFlag 
	Begin
		select distinct o.[name]
		from sysobjects o
		inner join syscomments c
		on o.[id] = c.[id]
		where c.[text] like '%' +@iFind+ '%'
	End

	Else If 'Z' = @iFlag 
	Begin
		Select * From Sysobjects
		where	Type = 'P'
		And		Name Like '%' +@iFind+ '%'	
		order by crdate desc, name asc
	End

	Else If 'X' = @iFlag 
	Begin
		Select * From Sysobjects
		where	Type = 'P'
		order by crdate asc
	End
```

### DB별 접속자 조회
```sql
SELECT DB_NAME(dbid) as 'DB이름',
       dbid,
       S.spid,
       S.loginame as '접속자명',
       S.login_time as '로그인 시간',
       S.last_batch as '마지막 실행시간',
       C.client_net_address  as '접속 IP' ,
          S.program_name as '접속 프로그램',
          S.cmd as '현재 실행중인 명령어'
FROM   sys.sysprocesses S,
       sys.dm_exec_connections C
WHERE  S.spid = C.session_id
```

### 프로시저 최신 변경 이력조회
```sql
SELECT	
      SPECIFIC_CATALOG -- DB 이름
    , SPECIFIC_SCHEMA -- 스키마 이름
    , SPECIFIC_NAME -- 프로시저나 함수의 이름
    , ROUTINE_TYPE  -- 저장 프로시저인 경우 'PROCEDRUE', 함수의 경우 'FUNCTION'
    , ROUTINE_DEFINITION -- 저장프로시저 또는 함수의 내용
    , CREATED -- 생성일
    , LAST_ALTERED -- 마지막 수정일
FROM INFORMATION_SCHEMA.ROUTINES
WHERE ROUTINE_TYPE = 'PROCEDURE'
AND	LAST_ALTERED  >= '2023-07-04' + ' 00:00:00.000'
Order by LAST_ALTERED Desc, SPECIFIC_NAME
```

### 마지막프로시저 사용수행시간 확인
```sql
 		SELECT
 		       DB_NAME(s.database_ID),
 		       o.name,
 		       s.last_execution_time,
 		       s.type_desc,
 		       s.execution_count
 		FROM sys.dm_exec_procedure_stats s
 		INNER JOIN sys.objects o ON s.object_id = o.object_id
 		WHERE 1 =1
 		  AND o.name LIKE ('%Proc_ASP_Play_ReserveList%')  --Object Name
```

### 특정문자 포함 찾기
```sql
 		/**** 특정 문자 포함 찾기 S ****/
 		SELECT  ROUTINE_NAME , 'P' as type
 		FROM  INFORMATION_SCHEMA.ROUTINES WHERE   ROUTINE_DEFINITION LIKE '%tbl[_]settlereport[_]Master%' And ROUTINE_DEFINITION Like '%update%' And ROUTINE_DEFINITION Like '%CancelOrNot = %'--and ROUTINE_TYPE='PROCEDURE'
 		union
 		SELECT A.NAME , a.type
 		FROM dbo.sysobjects AS A JOIN dbo.syscomments AS B ON A.ID = B.ID
 		WHERE A.TYPE in ('P','TR','V') AND B.TEXT LIKE '%tbl[_]settlereport[_]Master%' And  B.TEXT LIKE '%update%' And  B.TEXT LIKE '%CancelOrNot%' ORDER BY type, ROUTINE_NAME
 		/****  특정 문자 포함 찾기 E ****/
```

### 아이디별 권한설정 조회
```sql
SELECT 
		ss_prin.[name]
	,	ss_prin.[principal_id]	--	DB Catalog마다 다름	[default_database_name]로 설정된 값을 사용한다.
	,	ss_prin.[default_database_name]
	,	ss_per.[type]	--	기타 권한 퇴사자 목적은 COSQ 권한만 거부(D) 확인할 것
	,	ss_prin.[is_disabled]	--	로그인(0/1 - 사용/사용안함)
	,	ss_per.[state]	--	데이터베이스 엔진 연결 권한(G/D - 허용/거부)
	,	ss_per.[state_desc]	--	데이터베이스 엔진 연결 권한(G/D - 허용/거부)
FROM sys.server_permissions ss_per 
	INNER JOIN  sys.server_principals ss_prin	ON ss_per.grantee_principal_id = ss_prin.principal_id
WHERE ss_prin.[name] in('MyNewAdminUser', 'MyNewAdminUser2', 'public')
order by
		ss_prin.[name] asc
```

### 스케쥴러 등록 조회
```sql
SELECT
--[tmpSCH].rn,
    [sJOB].[job_id] AS [JobID]
    , [sJOB].[name] AS [JobName]
	, [tmpSCH].recurrence + ' ' + [tmpSCH].frequency AS [recurrence]
	, [tmpSCH].[enabled] 
	, [tmpSCH].[description] 

    , [sJSTP].[step_name] AS [StepName]
    , [sJSTP].[command] AS [ExecutableCommand]
    , [sJSTP].[server] AS [server]
    , [sJSTP].[database_name] AS [Database]
	, [sJSTP].step_id
FROM
    [msdb].[dbo].[sysjobsteps] AS [sJSTP]
    INNER JOIN [msdb].[dbo].[sysjobs] AS [sJOB]
        ON [sJSTP].[job_id] = [sJOB].[job_id]
    LEFT JOIN [msdb].[dbo].[sysjobsteps] AS [sOSSTP]
        ON [sJSTP].[job_id] = [sOSSTP].[job_id]
        AND [sJSTP].[on_success_step_id] = [sOSSTP].[step_id]
    LEFT JOIN [msdb].[dbo].[sysjobsteps] AS [sOFSTP]
        ON [sJSTP].[job_id] = [sOFSTP].[job_id]
        AND [sJSTP].[on_fail_step_id] = [sOFSTP].[step_id]
    LEFT JOIN [msdb].[dbo].[sysproxies] AS [sPROX]
        ON [sJSTP].[proxy_id] = [sPROX].[proxy_id]
	LEFT JOIN (select row_number() over (partition by c.name order by c.run_requested_date desc) as rn,
               b.job_id, 
               c.name, 
               a.name as [a_name], 
               c.run_requested_date, 
               c.next_scheduled_run_date, 
               case freq_type 
                 when 4 then '매 ' + cast(freq_interval as varchar(3)) + '일'
                 when 8 then '매 ' + cast(freq_recurrence_factor as varchar(3)) + '주 ' 
                   + case when freq_interval & 1 = 1 then '일요일' else '' end
                   + case when freq_interval & 2 = 2 then ', 월요일' else '' end
                   + case when freq_interval & 4 = 4 then ', 화요일' else '' end
                   + case when freq_interval & 8 = 8 then ', 수요일' else '' end
                   + case when freq_interval & 16 = 16 then ', 목요일' else '' end
                   + case when freq_interval & 32 = 32 then ', 금요일' else '' end
                   + case when freq_interval & 64 = 64 then ', 토요일' else '' end
                 when 16 then '매월 ' + cast(freq_recurrence_factor as varchar(3)) + '일'
                 when 32 then '매 ' + cast(freq_recurrence_factor as varchar(3)) + ' 개월마다 ' 
                   + case freq_relative_interval
                       when 1 then '첫번째'
                       when 2 then '두번째'
                       when 4 then '세번째'
                       when 8 then '네번째'
                       when 16 then '마지막' 
                     end + ' ' 
                   + case freq_interval 
                       when 1 then '일요일'
                       when 2 then '월요일'
                       when 3 then '화요일'
                       when 4 then '수요일'
                       when 5 then '목요일'
                       when 6 then '금요일'
                       when 7 then '토요일'
                       when 8 then '일요일'
                       when 9 then '주중'
                       when 10 then '주말'
                     end
               end as recurrence, 
               case freq_subday_type 
			     when 1 then FORMAT (ticket2000.dbo.GetCurrDateTime(convert(bigint, convert(varchar(8),active_start_date) + right('000000' + convert(varchar(6), active_start_time ),6))), 'tt hh:mm')
                 --when 1 then stuff(stuff(right('000000' + cast(active_start_time as varchar(6)), 6), 3, 0, ':'), 6, 0, ':') + '에 발생'
                 when 2 then '매일 ' + cast(freq_subday_interval as varchar(3)) + '초('+ stuff(stuff(right('000000' + cast(active_start_time as varchar(6)), 6), 3, 0, ':'), 6, 0, ':') + ' 에서 '
                   + stuff(stuff(right('000000' + cast(active_end_time as varchar(6)), 6), 3, 0, ':'), 6, 0, ':') + ' 사이) 간격으로 발생'
                 when 4 then '매일 ' + cast(freq_subday_interval as varchar(3)) + ' 분(' + stuff(stuff(right('000000' + cast(active_start_time as varchar(6)), 6), 3, 0, ':'), 6, 0, ':') + ' 에서 ' 
                   + stuff(stuff(right('000000' + cast(active_end_time as varchar(6)), 6), 3, 0, ':'), 6, 0, ':')+ ' 사이) 간격으로 발생'
                 when 8 then '매일 ' + cast(freq_subday_interval as varchar(3)) + ' 시간('+ stuff(stuff(right('000000' + cast(active_start_time as varchar(6)), 6), 3, 0, ':'), 6, 0, ':') + ' 에서 ' 
                   + stuff(stuff(right('000000' + cast(active_end_time as varchar(6)), 6), 3, 0, ':'), 6, 0, ':')+ ' 사이) 간격으로 발생' 
               end as frequency, 
               a.enabled, 
               d.description, 
               'last_run_duration' = stuff(stuff(replace(str(lastrun.run_duration,6,0),' ','0'),3,0,':'),6,0,':')
          from msdb.dbo.SYSSCHEDULES as a
         inner join msdb.dbo.SYSJOBSCHEDULES  as b
            on a.schedule_id = b.schedule_id
         inner join (select j.job_id,
                            j.name,  
                            ja.run_requested_date,                
                            ja.next_scheduled_run_date
							, ja.session_id
                       from msdb.dbo.SYSJOBACTIVITY as ja 
                       left outer join msdb.dbo.SYSJOBHISTORY as jh 
                         on ja.job_history_id = jh.instance_id
                      inner join msdb.dbo.SYSJOBS_VIEW as j 
                         on ja.job_id = j.job_id  
					  where ja.session_id = ( select max(max_sja. session_id) from msdb.dbo.SYSJOBACTIVITY max_sja)                     
                    ) c
            on b.job_id = c.job_id
         inner join msdb.dbo.SYSJOBS as d
            on b.job_id = d.job_id
          left outer join (select j1.job_id, 
                                  j1.run_duration, 
                                  j1.run_date, 
                                  j1.run_time, 
                                  j1.message
                             from msdb.dbo.SYSJOBHISTORY as j1
                            where instance_id = (select max(instance_id) 
                                                   from msdb.dbo.SYSJOBHISTORY j2 
                                                  where j2.job_id = j1.job_id
                                                )
                          ) as lastrun
            on b.job_id = lastrun.job_id
         
       ) as tmpSCH
	   ON [sJSTP].[job_id] = [tmpSCH].[job_id] 
WHERE
1=1
--and	[tmpSCH].rn = 1
--and [sJOB].[job_id] = '0DA6B4C7-0DEF-4150-A5C5-B7572186B2DC'
--and [sJOB].[job_id] = '4B688E88-A9C8-4D93-8924-ACCFAEEC5F71'
--and [sJOB].[job_id] = '17AF9FC5-8C1D-4D9B-A98F-BC390726F773'
--and [sJOB].[job_id] = '4CF4703D-63CD-45AD-926E-B386330C1BC5'
--and [sJOB].[job_id] = '7AE7C127-0F99-4494-AB71-D4CCB48D1F9F'
--and [sJOB].[job_id] = '62B5B898-156E-4659-BB39-033FF4C26430'
ORDER BY
		[sJSTP].[job_id] desc, [JobName], [sJSTP].[step_id]
```

### 테이블 용량 조회
```sql
SELECT
    OBJECT_SCHEMA_NAME(a2.object_id) AS SchemaName,
    a2.name AS TableName,
    a1.rows as [RowCount],
    CAST(ROUND(((a1.reserved + ISNULL(a4.reserved,0)) * 8) / 1024.00, 2) AS NUMERIC(36, 2)) AS ReservedSize_MB,
    CAST(ROUND(a1.data * 8 / 1024.00, 2) AS NUMERIC(36, 2)) AS DataSize_MB,
    CAST(ROUND((CASE WHEN (a1.used + ISNULL(a4.used,0)) > a1.data THEN (a1.used + ISNULL(a4.used,0)) - a1.data ELSE 0 END) * 8 / 1024.00, 2) AS NUMERIC(36, 2)) AS IndexSize_MB,
    CAST(ROUND((CASE WHEN (a1.reserved + ISNULL(a4.reserved,0)) > a1.used THEN (a1.reserved + ISNULL(a4.reserved,0)) - a1.used ELSE 0 END) * 8 / 1024.00, 2) AS NUMERIC(36, 2)) AS UnusedSize_MB
FROM
    (SELECT 
        ps.object_id,
        SUM (CASE WHEN (ps.index_id < 2) THEN row_count ELSE 0 END) AS [rows],
        SUM (ps.reserved_page_count) AS reserved,
        SUM (CASE
                WHEN (ps.index_id < 2) THEN (ps.in_row_data_page_count + ps.lob_used_page_count + ps.row_overflow_used_page_count)
                ELSE (ps.lob_used_page_count + ps.row_overflow_used_page_count)
            END
            ) AS data,
        SUM (ps.used_page_count) AS used
    FROM sys.dm_db_partition_stats ps
    GROUP BY ps.object_id) AS a1
LEFT OUTER JOIN 
    (SELECT 
        it.parent_id,
        SUM(ps.reserved_page_count) AS reserved,
        SUM(ps.used_page_count) AS used
     FROM sys.dm_db_partition_stats ps
     INNER JOIN sys.internal_tables it ON (it.object_id = ps.object_id)
     WHERE it.internal_type IN (202,204)
     GROUP BY it.parent_id) AS a4 ON (a4.parent_id = a1.object_id)
INNER JOIN sys.all_objects a2  ON ( a1.object_id = a2.object_id ) 
WHERE a2.type <> N'S' and a2.type <> N'IT'
and (a2.name like 'tbl_MoveComplete%'
or
a2.name = 'tbl_MoveComplete'

)
ORDER BY ReservedSize_MB DESC
```
참조 : https://mozi.tistory.com/449

### 로그인계정관리
```sql
USE [master]
GO

SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
/* ApplicationName=QueryPie Proxy */ ALTER	PROCEDURE	[dbo].[sp_ServerLoginfinished]
AS
	-- 관리자권한외 접근(실행) 거부용 : 현재 보안 컨텍스트로는 서버 보안 주체 "userid"이(가) 데이터베이스 "model"에 액세스할 수 없습니다.
	DECLARE  @object_id int
	select top  1 @object_id = object_id from [model].[sys].[all_columns] where 1=2
	-- 관리자권한외 접근(실행) 거부용 : 현재 보안 컨텍스트로는 서버 보안 주체 "userid"이(가) 데이터베이스 "model"에 액세스할 수 없습니다.
	
	IF DATEPART(weekday, GETDATE()) NOT IN (2)	--월요일만 발송됨.
	BEGIN
		RETURN
	END
	--------------------------------------------------------------------------------------------------------
	-- 임시테이블 삭제
	--------------------------------------------------------------------------------------------------------
	IF ( SELECT ticket2000.dbo.Proc_Object_Find(N'tempdb.[dbo].#T_01', N'U') ) IS NOT NULL
	Begin
			Drop table #T_01
			Drop table #T_02
			--Select * from #T_01
	End
	--------------------------------------------------------------------------------------------------------
	-- 임시테이블 삭제
	--------------------------------------------------------------------------------------------------------
	IF ( SELECT ticket2000.dbo.Proc_Object_Find(N'tempdb.[dbo].#T_02', N'U') ) IS NOT NULL
	Begin
			Drop table #T_02
			--Select * from #T_02
	End

	set nocount on
	DECLARE 
	@Database_Name sysname ,
	@DBUserName sysname 


	declare @sql1 nvarchar(max)
	declare @sql2 nvarchar(max)
	declare @sql3 nvarchar(max)
	declare @permission table (
	Database_Name sysname,
	LoginName sysname null,
	DBUserName sysname null,
	UserType sysname null,
	[role] sysname null,
	PermissionType sysname null,
	PermissionState sysname null,
	ObjectType sysname null,
	ObjectName sysname null,
	ColumnName sysname null,
	CreateDate datetime null,
	DropYN sysname null
	)
	declare @dbs table (dbname sysname)
	declare @Next sysname
	INSERT INTO @dbs
	select name from sys.databases  --where name = 'ticket2000' order by name
	select top 1 @Next = dbname from @dbs


	while (@@rowcount<>0)
	begin
	set @sql1 =''
	--print '@Next : ' + @Next
	Set @sql1 = @sql1 + 'use [' + @Next + ']
	SELECT
		[DatabaseName] = DB_NAME(),     
		   [LoginName] = ulogin.[name],
		[DBUserName] = princ.[name],
		[UserType] = CASE princ.[type]
						WHEN ''S'' THEN ''SQL User''
						WHEN ''U'' THEN ''Windows User''
					 END,
		[Role] = null,    
		[PermissionType] = perm. [permission_name],     
		[PermissionState] = perm. [state_desc],     
		[ObjectType] = obj. type_desc,--perm.[class_desc],     
		[ObjectName] = OBJECT_NAME( perm.major_id ),
		[ColumnName] = col. [name],
		[CreateDate] = princ.create_date,
		[DropYN] = ''삭제''
	FROM  
		sys.database_principals princ
	LEFT JOIN
		sys.syslogins ulogin on princ .[sid] = ulogin .[sid]
	LEFT JOIN       
		--Permissions
		sys.database_permissions perm ON perm .[grantee_principal_id] = princ .[principal_id]
	LEFT JOIN
		--Table columns
		sys.columns col ON col .[object_id] = perm .major_id
						AND col .[column_id] = perm .[minor_id]
	LEFT JOIN
		sys.objects obj ON perm .[major_id] = obj .[object_id]
	WHERE
		princ.[type] in (''S'', ''U'')
	--and princ.[name] = ''2020039''
	UNION
	--List all access provisioned to a sql user or windows user/group through a database or application role
	SELECT
		   [DatabaseName] = DB_NAME(), 
		[LoginName] = ulogin.[name],
		[DBUserName] = roleprinc.[name],
		[UserType] = CASE memberprinc.[type]
						WHEN ''S'' THEN ''SQL User''
						WHEN ''U'' THEN ''Windows User''
					 END,
		[Role] = roleprinc. [name],    
		[PermissionType] = perm. [permission_name],     
		[PermissionState] = perm. [state_desc],     
		[ObjectType] = obj. type_desc,--perm.[class_desc], 
		[ObjectName] = OBJECT_NAME( perm.major_id ),
		[ColumnName] = col. [name],
		[CreateDate] = memberprinc.create_date,
		[DropYN] = ''삭제''
	FROM  
		--Role/member associations
		sys.database_role_members members
	JOIN
		--Roles
		sys.database_principals roleprinc ON roleprinc .[principal_id] = members .[role_principal_id]
	JOIN
		--Role members (database users)
		sys.database_principals memberprinc ON memberprinc .[principal_id] = members .[member_principal_id]
	LEFT JOIN
		--Login accounts
		sys.syslogins ulogin on memberprinc .[sid] = ulogin .[sid]
	LEFT JOIN       
		--Permissions
		sys.database_permissions perm ON perm .[grantee_principal_id] = roleprinc .[principal_id]
	LEFT JOIN
		--Table columns
		sys.columns col on col .[object_id] = perm .major_id
						AND col .[column_id] = perm .[minor_id]
	LEFT JOIN
		sys.objects obj ON perm .[major_id] = obj .[object_id]
	--where
	--	memberprinc.[name] = ''2020039''
	UNION
	--List all access provisioned to the public role, which everyone gets by default
	SELECT
		   [DatabaseName] = DB_NAME(),
		[LoginName] = ''{All Users}'',
		   [DBUserName] = ''{All Users}'',
		[UserType] = ''{All Users}'',
		[Role] = roleprinc. [name],    
		[PermissionType] = perm. [permission_name],     
		[PermissionState] = perm. [state_desc],     
		[ObjectType] = obj. type_desc,--perm.[class_desc],
		[ObjectName] = OBJECT_NAME( perm.major_id ),
		[ColumnName] = col. [name],
		[CreateDate] = roleprinc.create_date,
		[DropYN] = ''삭제''
	FROM  
		--Roles
		sys.database_principals roleprinc
	LEFT JOIN       
		--Role permissions
		sys.database_permissions perm ON perm .[grantee_principal_id] = roleprinc .[principal_id]
	LEFT JOIN
		--Table columns
		sys.columns col on col .[object_id] = perm .major_id
						AND col .[column_id] = perm .[minor_id]                 
	JOIN
		--All objects 
		sys.objects obj ON obj .[object_id] = perm .[major_id]
	WHERE
		--Only roles
		roleprinc.[type] = ''R'' AND
		--Only public role
		roleprinc.[name] = ''public'' AND
		--Only objects of ours, not the MS objects
		obj.is_ms_shipped = 0
		--and roleprinc.[name] = ''2020039''
	ORDER BY
		princ.[Name] ,
		OBJECT_NAME(perm .major_id),
		col.[name] ,
		perm.[permission_name] ,
		perm.[state_desc] ,
		obj.type_desc --perm.[class_desc]
		'

	--print isnull(@sql1, 'No')

	INSERT INTO @permission
	EXEC (@sql1)
	DELETE @dbs WHERE dbname = @Next




	select top 1 @Next = dbname from @dbs

	end	--	WHILE 종료
	set nocount off

	-- 접속아이디만 존재하는 경우 DB아이디는 없음 2023-07-17
	-- 문자열 초과(4000 byte)로 두번째 쿼리 실행
	INSERT INTO @dbs
	select name from sys.databases  -- where name in('master', 'ticket2000') order by name
	select top 1 @Next = dbname from @dbs

	while (@@rowcount<>0)
	begin
	set @sql3 =''
	--print '@Next : ' + @Next
	Set @sql3 = @sql3 + 'use [' + @Next + ']
	--List not mapping database user
	SELECT 
		[DatabaseName] = '''',     
		[LoginName] = lgn.[name],
		[DBUserName] = NULL,
		[UserType] = CASE lgn.[type]
						WHEN ''S'' THEN ''SQL User''
						WHEN ''U'' THEN ''Windows User''
					 END,
		[Role] = SUSER_NAME(rm.role_principal_id),    
		[PermissionType] = NULL,
		[PermissionState] = NULL,
		[ObjectType] = NULL,
		[ObjectName] = NULL,
		[ColumnName] = NULL,
		[CreateDate] = lgn.create_date,
		[DropYN] = ''삭제''
	FROM 		sys.server_principals lgn
		LEFT JOIN sys.database_principals roleprinc
		ON lgn.sid = roleprinc.sid
		LEFT JOIN sys.server_role_members rm
		ON lgn.principal_id = rm.member_principal_id 
	WHERE 
			roleprinc.sid is null
		--AND lgn.[name] in(''N15479'', ''N07708'')

		'

	--print '@sql3 : ' + isnull(@sql3, 'No')

	INSERT INTO @permission
	EXEC (@sql3)
	DELETE @dbs WHERE dbname = @Next




	select top 1 @Next = dbname from @dbs

	end	--	WHILE 종료
	set nocount off

	SELECT 
		DISTINCT LoginName, CreateDate= MIN(CreateDate), [role] = MIN([role])
	INTO #T_01
	FROM @permission
	GROUP BY LoginName

	SELECT 
		DISTINCT LoginName, CreateDate, Database_Name
	INTO #T_02
	FROM @permission


------------------ 삭제 대상 : -1year 이후 ~ today

Declare   @CheckSDate	Datetime
		, @CheckEDate	Datetime
		, @pBody		Varchar(Max)
		, @ErrCnt		Int

Set @pBody = ''

SET @pBody  =	'<style type="text/css"> table {font-size: 10pt;} </style>
				실행시간 : ' + convert(varchar(20), getdate(), 121) + ' - ' +
				'<strong><font size="2em" color="red">' + @@SERVERNAME + '</font></strong> DB - 사용중 로그인계정  <br>
				DB관리자는 ITGC(보안정책)에 의하여 사용자계정수집 1년이 지난 "2024-04-10" 평가 기준을 변경해야합니다.<br>
				master..[sp_ServerLoginfinished] 확인해주세요.<br>
				<br><br>
				<table border=1><tr><td>OrgName</td><td>StaffName</td><td>LoginName</td><td>CreateDate</td>
				</tr>'

Select	@pBody = @pBody 
				+ '<tr>'
				+ '<td>' + 	RTrim(ISNULL((SELECT d.OrgName FROM ticket2000.dbo.tbl_Dept_Staff AS s INNER JOIN ticket2000.dbo.tbl_Dept AS d on s.DeptCode = d.DeptCode WHERE s.StaffNo = a.LoginName),'')) + '</td>'
				+ '<td>' + 	RTrim(ISNULL((SELECT s.StaffName FROM ticket2000.dbo.tbl_Dept_Staff AS s WHERE s.StaffNo = a.LoginName),'')) + '</td>'
				+ '<td>' + 	case when a.[role] in ('sysadmin') then '<strong><font size="2em" color="red">' + RTrim(ISNULL(LoginName,'')) + '(sysadmin자동화관리제외)'+ '</font></strong>' else
				RTrim(ISNULL(LoginName,'')) + '</td>' end
				+ '<td>' + 	convert(varchar, a.CreateDate,121) + '</td>'
				+ '</tr>'
		----------------------- 시작 ------ 2224.04.10(데이터수집1년후임)에 아래의 구문으로 변경할 것.
--select 
--	OrgName = (SELECT d.OrgName FROM ticket2000.dbo.tbl_Dept_Staff AS s INNER JOIN ticket2000.dbo.tbl_Dept AS d on s.DeptCode = d.DeptCode WHERE s.StaffNo = a.LoginName) ,
--	StaffName = (SELECT s.StaffName FROM ticket2000.dbo.tbl_Dept_Staff AS s WHERE s.StaffNo = a.LoginName) ,
--	LoginName, 
--	a.CreateDate
--	, *
from #T_01 a
	left outer join master.dbo.tbl_ServerLoginAccessHistory b on a.LoginName = b.loginame
where
		b.loginame is null
	and a.LoginName not in(
			-- 삭제 제외 계정
			'public'
		,	'diskadmin'
		,	'processadmin'
		,	'distributor_admin'
		,	'securityadmin'
		,	'serveradmin'
		,	'setupadmin'
		,	'sysadmin'
		,	'{All Users}'
		,	'ASPMUser'
		,	'sa'
		,	'batch'
		,	'schedule'
		,	'matahari'
		,	'ENT_TicketTest_Service'
		,	'ENT_TicketBatch_Service'
		,	'ENT_TicketWeb_Service'
		,	'ENT_TicketBulk_Service'
		,	'ENT_TicketXml_Service'
		,	'ENT_DMS_Service'
		,	'ENT_DES_Service'
		,	'ENT_DI_Service'
		,	'GPUser'
		,	'batch'
	)
	and a.LoginName Not Like '##%##'
	and a.LoginName Not Like 'NT SERVICE\%'
	and a.LoginName Not Like 'NT AUTHORITY\%'
	and a.LoginName Not Like 'TICKET2000\%'

ORDER BY a.LoginName
		----------------------- 종료 ------ 2224.04.10(데이터수집1년후임)에 아래의 구문으로 변경할 것.
/*
		----------------------- 시작 ------ 2224.04.10(데이터수집1년후임)에 위의 구문을 변경할 것.
		-----------------------	-1년전 데이터중 최근(3개월간) 로그인 기록이 없어서 삭제할 아이디
select 
	OrgName = (SELECT d.OrgName FROM Ticket2000..tbl_Dept_Staff AS s INNER JOIN Ticket2000..tbl_Dept AS d on s.DeptCode = d.DeptCode WHERE s.StaffNo = baseyear.loginame) ,
	StaffName = (SELECT s.StaffName FROM Ticket2000..tbl_Dept_Staff AS s WHERE s.StaffNo = baseyear.loginame) ,
	baseyear.*
from
(
	select distinct z.loginame, createdate as OneyearloginTime
	from master.dbo.tbl_ServerLoginAccessHistory z
	where
			--createdate < '2023-04-05 00:07:03.973'		-- -1년 이전 로그인 기록
			createdate <  DATEADD(YEAR, -1 , GETDATE()) 		-- -1년 로그인 기록
) baseyear
	left outer join 
(		
	select distinct z.loginame
	from master.dbo.tbl_ServerLoginAccessHistory z
	where
			--createdate > '2023-04-07 00:00:00.000'		-- 3개월 ~ 조회일 로그인 기록
			createdate > DATEADD(MONTH, -3 , GETDATE()) 
) estimate
on baseyear.loginame = estimate.loginame
where
		estimate.loginame is null
ORDER BY
	baseyear.[loginame]
		----------------------- 종료 ------ 2224.04.10(데이터수집1년후임)에 위의 구문을 변경할 것.
*/

Set @ErrCnt = @@Rowcount


SET @pBody = @pBody + '</table>'

--print @pBody

Declare @recipients_1 nvarchar(max)
set @recipients_1 = ''

IF @ErrCnt > 0 Begin

SELECT @recipients_1 = LEFT([Col], Len([Col])-1)
FROM (
	SELECT DISTINCT
		(SELECT email + ';'
		FROM master..[tbl_taskemail] where taskgroup = a.taskgroup FOR XML PATH('')) AS [Col]
	FROM master..[tbl_taskemail] a

) z
	--PRINT @recipients_1
	EXEC DBMAIL.msdb.dbo.sp_send_dbmail    
		@profile_name = 'SMTP21',
		@recipients = @recipients_1,
		@body_format ='HTML',
		@subject = '[DEV] 서버로그인계정목록' ,
		@body = @pBody
End
```

### 프로시저 자동폐기
```sql
ALTER PROC [dbo].[sp_ExpireObjectRemove]
AS
	--튜닝추가 Lock 발생
	SET NOCOUNT ON;
	SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;

	-- 관리자권한외 접근(실행) 거부용 : 현재 보안 컨텍스트로는 서버 보안 주체 "userid"이(가) 데이터베이스 "model"에 액세스할 수 없습니다.
	DECLARE  @object_id int
	select top  1 @object_id = object_id from [model].[sys].[all_columns] where 1=2

	DECLARE @iCurrHour	INT
	DECLARE @iCurrMi	INT
	-- 모니터링이 가능한 영업시간에만 운영함.
	SET @iCurrHour =  DATEPART(hh, DATEADD(hour, 0, CONVERT(VARCHAR, GETDATE(),120))) 
	SET @iCurrMi =  DATEPART(mi, DATEADD(mi, 0, CONVERT(VARCHAR, GETDATE(),120))) 
	
	-- AM 09:00 ~ AM 09:05 "매 3분마다" 스케쥴러에서 호출됨.
	IF NOT (@iCurrHour = 9 and (@iCurrMi >= 0 and @iCurrMi < 5))
	BEGIN
		PRINT 'PASS'
		RETURN
	END
	ELSE
	BEGIN
		PRINT '영업시간'
	END

	DECLARE @pToday		DATETIME
	DECLARE @pBackupDate		VARCHAR(8)

	SET @pToday = GETDATE() - 7	-- 7일전에 생성된 객체 삭제
	SET @pBackupDate = CONVERT(VARCHAR(8), @pToday, 112)

	DECLARE @sql1 nvarchar(max)
	DECLARE @sql2 nvarchar(max)
	DECLARE @ExpireObject table (
	SPECIFIC_CATALOG sysname,
	SPECIFIC_SCHEMA sysname null,
	SPECIFIC_NAME sysname null,
	ROUTINE_TYPE sysname null,
	CREATED DATETIME null,
	LAST_ALTERED DATETIME null
	)

	DECLARE @dbs table (dbname sysname)
	DECLARE @Next sysname
	insert into @dbs
	select [name] from sys.databases  where [name] in('PlayDic', 'ticket2000') order by name
	select top 1 @Next = dbname from @dbs

	while (@@rowcount<>0)
	begin
		set @sql1 =''
		--print '@Next : ' + @Next
		Set @sql1 = @sql1 + 'use [' + @Next + ']
		SELECT
	      SPECIFIC_CATALOG -- DB 이름
	    , SPECIFIC_SCHEMA -- 스키마 이름
	    , SPECIFIC_NAME -- 프로시저나 함수의 이름
	    , ROUTINE_TYPE  -- 저장 프로시저인 경우 PROCEDRUE, 함수의 경우 FUNCTION
	    , CREATED -- 생성일
	    , LAST_ALTERED -- 마지막 수정일

		FROM INFORMATION_SCHEMA.ROUTINES
		WHERE ROUTINE_TYPE IN( ''PROCEDURE'', ''FUNCTION'')
		AND	LAST_ALTERED  >= ''' + @pBackupDate + ''' + '' 00:00:00.000''
		AND	LAST_ALTERED  <= ''' + @pBackupDate + ''' + '' 23:59:59.999''
		AND	LAST_ALTERED = CREATED
		AND	RIGHT(SPECIFIC_NAME,11) = ''bak'' + ''' + @pBackupDate + '''
		ORDER BY LAST_ALTERED DESC, ROUTINE_TYPE, SPECIFIC_NAME
		'
		--PRINT @sql1
		INSERT INTO @ExpireObject
		EXEC (@sql1)
		DELETE @dbs WHERE dbname = @Next

		select top 1 @Next = dbname from @dbs

	end	--	WHILE 종료
	SET NOCOUNT OFF

	--select * from @ExpireObject

------------- DROP 객체
	set @sql2 = ''
	
------------	DROP 객체
	SELECT   @sql2 = ISNULL(LEFT(Col, LEN(Col)-1),'') 
		FROM (
				SELECT DISTINCT
								 (SELECT  + 'USE [' + SPECIFIC_CATALOG + ']' + CHAR(10) + 
									'DROP ' + ROUTINE_TYPE + ' ' + SPECIFIC_NAME + ' ' + CHAR(10) + '' + CHAR(10)
									FROM @ExpireObject a 
									ORDER BY [SPECIFIC_CATALOG], [ROUTINE_TYPE], [SPECIFIC_NAME]
									FOR XML PATH('')) AS [Col]
									
				FROM @ExpireObject 
		) A

	IF @sql2 IS NOT NULL 
	BEGIN
		PRINT @sql2
--		EXEC (@sql2)

		Declare   
		  @CheckSDate	Datetime
		, @CheckEDate	Datetime
		, @pBody		Varchar(Max)
		, @ErrCnt		Int

		SET @pBody = ''
		SET @pBody = @pBody + '<style type="text/css"> table {font-size: 10pt;} </style>
				실행시간 : ' + convert(varchar(20), getdate(), 121) + ' - ' +
				'<strong><font size="2em" color="red">' + @@SERVERNAME + '</font></strong> DB - 백업만료객체 삭제 결과(Done)  <br>
				master..[sp_ExpireObjectRemove] 확인해주세요.<br>
				<br><br>
				<table border=1><tr><td>DB 이름</td><td>스키마 이름</td><td>프로시저나 함수의 이름</td><td>객체유형</td><td>생성일</td><td>마지막 수정일</td>
				</tr>' 

		Select @pBody = @pBody 
			 + '<tr>'
			 + '<td>' + 	RTrim(ISNULL(SPECIFIC_CATALOG,'')) + '</td>' -- DB 이름
			 + '<td>' + 	RTrim(ISNULL(SPECIFIC_SCHEMA,'')) + '</td>' -- 스키마 이름
			 + '<td>' + 	RTrim(ISNULL(SPECIFIC_NAME,'')) + '</td>' -- 프로시저나 함수의 이름
			 + '<td>' + 	RTrim(ISNULL(ROUTINE_TYPE,'')) + '</td>'  -- 저장 프로시저인 경우 'PROCEDRUE', 함수의 경우 'FUNCTION'
			 + '<td>' + 	RTrim(ISNULL(CONVERT(VARCHAR(20),CREATED, 121),'')) + '</td>' -- 생성일
			 + '<td>' + 	RTrim(ISNULL(CONVERT(VARCHAR(20),LAST_ALTERED, 121),'')) + '</td>' -- 마지막 수정일
			 + '</tr>'
	--	SELECT
	 --     SPECIFIC_CATALOG -- DB 이름
	 --   , SPECIFIC_SCHEMA -- 스키마 이름
	 --   , SPECIFIC_NAME -- 프로시저나 함수의 이름
	 --   , ROUTINE_TYPE  -- 저장 프로시저인 경우 'PROCEDRUE', 함수의 경우 'FUNCTION'
	 --   , ROUTINE_DEFINITION -- 저장프로시저 또는 함수의 내용
	 --   , CREATED -- 생성일
	 --   , LAST_ALTERED -- 마지막 수정일
		--, RIGHT(SPECIFIC_NAME,8)
		FROM @ExpireObject
		ORDER BY LAST_ALTERED DESC, SPECIFIC_NAME

		Set @ErrCnt = @@Rowcount

		SET @pBody = @pBody + '</table>'
	END



print @pBody

Declare @recipients_1 nvarchar(max)
set @recipients_1 = ''

IF @ErrCnt > 0 Begin

SELECT @recipients_1 = LEFT([Col], Len([Col])-1)
FROM (
	SELECT DISTINCT
		(SELECT email + ';'
		FROM master..[tbl_taskemail] where taskgroup = a.taskgroup FOR XML PATH('')) AS [Col]
	FROM master..[tbl_taskemail] a
	WHERE taskgroup = 'sp_ExpireObjectRemove'

) z
	PRINT @recipients_1
	EXEC DBMAIL.msdb.dbo.sp_send_dbmail    
		@profile_name = 'SMTP21',
		@recipients = @recipients_1,
		@body_format ='HTML',
		@subject = '[DEV] 공연 백업만료 객체 폐기' ,
		@body = @pBody
End
```

### 스케쥴 비동기화실행
```sql
/*  
sp_async_execute - asynchronous execution of T-SQL command or stored prodecure  
2012 Antonin Foller, Motobit Software, www.motobit.com  

샘플
execute sp_async_execute 'execute ticket2000..Proc_Test' ,'Proc_Test' 
execute sp_async_execute 'execute ticket2000..Proc_Test_2 ''01'''  
*/  
use [master]
GO

ALTER PROCEDURE sp_async_execute(@sql varchar(4000), @jobname varchar(200) = null,   
@database varchar(200)= null, @owner varchar(200) = null ) AS BEGIN  
    SET NOCOUNT ON;  
  
    declare @id uniqueidentifier  
    --Create unique job name if the name is not specified  
    if @jobname is null 
	begin 
		set @jobname= 'async'  
		set @jobname = @jobname + '_' + convert(varchar(64),NEWID())  
	end
	else
	begin 
		set @jobname = 'async' + '_' +  + @jobname
	end
  
	-- Preventing Duplicate Executions
	if exists (select top 1 [name] from msdb.dbo.sysjobs where [name] = @jobname) return

    if @owner is null set @owner = 'sa'  
  
    --Create a new job, get job ID  
    execute msdb..sp_add_job @jobname, @owner_login_name=@owner, @job_id=@id OUTPUT  
  
    --Specify a job server for the job  
    execute msdb..sp_add_jobserver @job_id=@id  
  
    --Specify a first step of the job - the SQL command  
    --(@on_success_action = 3 ... Go to next step)  
    execute msdb..sp_add_jobstep @job_id=@id, @step_name='Step1', @command = @sql,   
        @database_name = @database, @on_success_action = 3   
  
    --Specify next step of the job - delete the job  
    declare @deletecommand varchar(200)  
    set @deletecommand = 'execute msdb..sp_delete_job @job_name='''+@jobname+''''  
    execute msdb..sp_add_jobstep @job_id=@id, @step_name='Step2', @command = @deletecommand  
  
    --Start the job  
    execute msdb..sp_start_job @job_id=@id  
  
END  
```

### 오래실행되는 쿼리 조회
```sql
/*
	단위 : 마이크로 초(usec)
	출력수치 : 밀리초(msec)
*/

SELECT TOP 100
		qs.sql_handle, 
       [Object_Name] = object_name(st.objectid),
       creation_time,
       last_execution_time,
       total_cpu_time = total_worker_time / 1000,
       avg_cpu_time = (total_worker_time / execution_count) / 1000,
       min_cpu_time = min_worker_time / 1000,
       max_cpu_time = max_worker_time / 1000,
       last_cpu_time = last_worker_time / 1000,
       total_time_elapsed = total_elapsed_time / 1000 ,
       avg_time_elapsed = (total_elapsed_time / execution_count) / 1000,
       min_time_elapsed = min_elapsed_time / 1000,
       max_time_elapsed = max_elapsed_time / 1000,
       avg_physical_reads = total_physical_reads / execution_count,
       avg_logical_reads = total_logical_reads / execution_count,
       execution_count,
       SUBSTRING(st.text, (qs.statement_start_offset/2) + 1,
             (
                   (
                         CASE statement_end_offset
                               WHEN -1 THEN DATALENGTH(st.text)
                               ELSE qs.statement_end_offset
                         END
                         - qs.statement_start_offset
                   ) /2
             ) + 1
       ) as statement_text
  FROM sys.dm_exec_query_stats qs
 CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
 WHERE Object_Name(st.objectid) IS NOT NULL
   AND st.dbid = DB_ID()
 ORDER BY db_name(st.dbid), total_worker_time / execution_count DESC
```

### 백업객체 이름 생성
```sql

/*
	-- 샘플보기
	EXEC Proc_DMLDDL_GetNamed

	--결과물 :  tmp_SV0777_tbl_CodeD_N03702_20230609
	exec Proc_DMLDDL_GetNamed '', 'SVO-777	N03702', 'tbl_CodeD/tbl_Booking_Seatasign', ''
	-- DML 공연 ticket200이 아닌 경우
	exec Proc_DMLDDL_GetNamed 'MV', 'SVO-777	N03702', 'tbl_CodeD/tbl_Booking_Seatasign', ''
	-- DML 기본값 공연 ticket200, 당일 추가 버전
	exec Proc_DMLDDL_GetNamed '', 'SVO-777	N03702', 'tbl_CodeD/tbl_Booking_Seatasign', '2'

	--결과물 :  [proc_test_V2_bak20230612]
	-- DDL 기본값 공연 ticket200 
	exec Proc_DMLDDL_GetNamed '', '', 'proc_test/proc_test_2', ''
	-- DDL ticket200, 당일 추가 버전
	exec Proc_DMLDDL_GetNamed '', '', 'proc_test/proc_test_2', '2'
*/
ALTER PROCEDURE	Proc_DMLDDL_GetNamed
		@sDB	varchar(max) = ''
	,	@sWorkspace	varchar(max) = ''
	,	@sTables	varchar(max) = ''
	,	@sVersion	int = NULL
AS

DECLARE
@tmpTable table (seq int identity,  code varchar(200))

Declare
		@iVal	varchar(max)
	,	@iJiraNo	varchar(max)
	,	@iStaffNo	varchar(max)
	,	@iVersion	varchar(max)
	,	@iDMLExec	varchar(max)
	,	@iDDLExec	varchar(max)
	,	@iToday		VARCHAR(8)

	SET @iDMLExec = 'exec Proc_DMLDDL_GetNamed '''', ''SVO-777	N03702'', ''tbl_CodeD/tbl_Booking_Seatasign'', ''''' 
	SET @iDDLExec = 'exec Proc_DMLDDL_GetNamed '''', '''', ''proc_test/proc_test_2'', '''''
	IF ( @sDB IS NULL OR @sDB = '') AND ( @sWorkspace IS NULL OR @sWorkspace = '') AND ( @sTables IS NULL OR @sTables = '') AND ( @sVersion IS NULL OR @sVersion = '')
	BEGIN
		SELECT 
			@iDMLExec AS DMLExec
		,	@iDDLExec AS DDLExec
		RETURN
	END

	set @iToday = CONVERT(VARCHAR(8), GETDATE(), 112)
	Set @iVersion = CASE WHEN @sVersion IS NOT NULL AND @sVersion != '' THEN '_V' + Right('0' + Convert(varchar, @sVersion), 1) ELSE '' END
	Set @sTables = CASE WHEN @sDB IS NOT NULL AND @sDB != '' THEN @sDB + '_' ELSE '' END
	Set @sWorkspace = REPLACE(REPLACE(@sTables, '[', ''), ']','')

	DECLARE @sql2 nvarchar(max)
	set @sql2 = ''

	select @iJiraNo = REPLACE(code, '-', '')  from  [dbo].[GetTokeningTable_flux](@sWorkspace, char(9)) where seq = 1
	select @iStaffNo = REPLACE(code, '-', '')  from  [dbo].[GetTokeningTable_flux](@sWorkspace, char(9)) where seq = 2
	--select * from  [dbo].[GetTokeningTable_flux]('tbl_CodeD	tbl_Booking_Seatasign	', char(9))

	--SELECT   @sql2 = LEFT(Col, LEN(Col)-1) 
	--	FROM (
	--			SELECT DISTINCT
	--							 (SELECT 'tmp_' + @iJiraNo + '_' + @sDB + [code] + @iVersion + '_' + @iStaffNo + '_' + @iToday + CHAR(10) 
	--								FROM [GetTokeningTable_flux](@sTables, '/') FOR XML PATH('')) AS [Col]
	--			FROM [GetTokeningTable_flux](@sTables, '/') A
	--	) A
	
	SELECT 'tmp_' + @iJiraNo + '_' + @sDB + [code] + @iVersion + '_' + @iStaffNo + '_' + @iToday as DMLName
	,	'[' + [code] + @iVersion + '_bak' + @iToday + ']' as DDLName
	FROM [GetTokeningTable_flux](@sTables, '/')
```
