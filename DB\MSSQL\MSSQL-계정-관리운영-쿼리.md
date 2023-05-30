### 데이터베이스 사용자 권한 조회(테이블 형식)
```sql
* 전체 계정에 대한 읽기, 쓰기, DDL, 소유자, 어드민 분포를 한눈에 볼 수 있으며 다른권한 보기도 확장 가능함.

SELECT L.name,
	ISNULL(R.db_datareader,'') [db_datareader],
	ISNULL(R.db_datawriter,'') [db_datawriter],
	ISNULL(R.db_ddladmin,'') [db_ddladmin],
	ISNULL(R.db_owner,'') [db_owner],
	ISNULL(R.eland_operator,'') [eland_operator],
	ISNULL(R.sysadmin,'') [sysadmin],
    CASE WHEN sp.is_disabled = 1 THEN '[X]Disabled'
        ELSE 'Enabled' END AS [status]	-- 사용자 아이디 사용여부
FROM sys.syslogins AS L
LEFT JOIN (
SELECT DatabaseUserName, 
	case when [db_datareader] is null then '' else 'O' end as [db_datareader], 
	case when [db_datawriter] is null then '' else 'O' end as [db_datawriter], 
	case when [db_ddladmin] is null then '' else 'O' end as [db_ddladmin], 
	case when [db_owner] is null then '' else 'O' end as [db_owner], 
	case when [eland_operator] is null then '' else 'O' end as [eland_operator],
	case when [sysadmin] is null then '' else 'O' end as [sysadmin] 
FROM ( SELECT isnull (DP2.name, 'No members') AS DatabaseUserName,DP1.name AS DatabaseRoleName 
	FROM sys.database_role_members AS DRM 
	RIGHT OUTER JOIN sys.database_principals AS DP1 ON DRM.role_principal_id = DP1.principal_id 
	LEFT OUTER JOIN sys.database_principals AS DP2 ON DRM.member_principal_id = DP2.principal_id 
	WHERE DP1.type = 'R' 
	
	UNION 
	SELECT name,'sysadmin' as DatabaseRoleName 
	FROM sys.syslogins where sysadmin=1 and name not like 'NT SERVICE%' ) AS result 
	PIVOT ( MAX(DatabaseRoleName) FOR DatabaseRoleName IN ([db_datareader],[db_datawriter],[db_ddladmin],[db_owner],[eland_operator],[sysadmin])) AS pivot_result 
	WHERE DatabaseUserName NOT IN ('dbo','No members') 
) AS R ON L.name=R.DatabaseUserName
RIGHT OUTER JOIN sys.server_principals sp
ON L.SID = sp.SID
WHERE L.name not like '##%' AND  L.name not like 'NT %'
ORDER BY L.name, R.DatabaseUserName

```