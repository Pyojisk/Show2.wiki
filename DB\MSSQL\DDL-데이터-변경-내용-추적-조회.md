### Type A
```sql
SELECT top 100 
    [name]-- 카탈로그의 특정 이름
  , [type_desc]  -- 저장 프로시저인 경우 'PROCEDRUE', 함수의 경우 'FUNCTION'
  , [definition] -- 저장프로시저 또는 함수의 정의 텍스트 처음 4000를 반환
                               -- 전체 정의 를 얻으려면 OBJECT_DEFINITION 함수 또는 sys. sql_modules 카탈로그 뷰를 참고
  , [create_date] -- 생성일
  , [modify_date] -- 마지막 수정일
FROM sys.sql_modules sm 
inner join sys.all_objects ao 
on sm.object_id = ao.object_id 
--WHERE
--	[type_desc] = 'Proc_Back_Menu_GetRoleMenuList_Tims20_sb'
--	[modify_date] > '2022-11-08 00:00:00.000'
order by [modify_date] desc
```

### Type B
```sql
Select top 100  
    SPECIFIC_CATALOG -- 카탈로그의 특정 이름
  , SPECIFIC_SCHEMA -- 스키마 이름
  , SPECIFIC_NAME -- 카탈로그의 특정 이름
  , ROUTINE_TYPE  -- 저장 프로시저인 경우 'PROCEDRUE', 함수의 경우 'FUNCTION'
  , ROUTINE_DEFINITION -- 저장프로시저 또는 함수의 정의 텍스트 처음 4000를 반환
                               -- 전체 정의 를 얻으려면 OBJECT_DEFINITION 함수 또는 sys. sql_modules 카탈로그 뷰를 참고
  , CREATED -- 생성일
  , LAST_ALTERED -- 마지막 수정일
From INFORMATION_SCHEMA.ROUTINES
Where ROUTINE_TYPE = 'PROCEDURE' -- FUNCTION
--	SPECIFIC_NAME = 'Proc_Back_Menu_GetRoleMenuList_Tims20_sb'
--	LAST_ALTERED > '2022-11-08 00:00:00.000'
Order by LAST_ALTERED Desc
```