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